# Adding Transactions to the TxPool and Approving Transactions in the TxPool
Now that we have constructed a proper transaction that has a gas price, we need to sign it and add it to our transaction pool. While, I will not go in to too much detail as to how from there blockmakers can effectively "mine" blocks rest assured I can guarantee that it takes all the transactions from the transaction pool without too many modifications to it.
We know, following the life cycle of the transaction starting in accounts/abi/bind/base.go, that transactions are then sent to pending txpool via transactor function sendTransaction which hits the internal/ethapi call
SendTransaction which hits the sendTx api of the public transaction pool api.

Below we can see the actual api is that is being called in eth/api_backend.go
```
func (b *EthApiBackend) SendTx(ctx context.Context, signedTx *types.Transaction) error {
	b.eth.txMu.Lock()
	defer b.eth.txMu.Unlock()

	b.eth.txPool.SetLocal(signedTx)
	return b.eth.txPool.Add(signedTx)
}
```
As we can see we are returning the result of adding signedTx to the transaction pool.

Now in the file core/txpool.go we have to make the necessary changes that will allow us to approve the transactions coming through with gas.
Next we have to delete the actual check to see if the gasprice is 0.

```
...

-	if tx.GasPrice().Cmp(common.Big0) != 0 {
-		return ErrInvalidGasPrice
-	}
...
```
Next, we need to add a line to check that the gasPrice is not too low for our pool for when we add the gas price oracle to address, and make sure our transactions are from our local pool following the design choices of geth.

```
...
+	local := pool.localTx.contains(tx.Hash())
+	// Drop transactions under our own minimal accepted gas price andrew
+	if !local && pool.minGasPrice.Cmp(tx.GasPrice()) > 0 {
+		return ErrCheap
 	}
...
```
Furthermore, we need to add back a few of Err messages, so we can use them to make sure we can use to debug later properly.
```
...
+	ErrInvalidSender = errors.New("Invalid sender")
+	ErrNonce         = errors.New("Nonce too low")
+	// ErrInvalidGasPrice    = errors.New("Gas price not 0")
+	ErrCheap              = errors.New("Gas price too low for acceptance")
+	ErrBalance            = errors.New("Insufficient balance")
+	ErrNonExistentAccount = errors.New("Account does not exist or account balance too low")
+	ErrUnderpriced        = errors.New("Gas value too low")
...
```
Now our pool is utilizing a minGasPrice which isn't in the txpool struct so we also need to add that in our txpool struct
```
...
+	minGasPrice *big.Int
...
```
Having done that we need to make modifications to our constructor for our txpool
```
...

+		minGasPrice:  new(big.Int),
 		pendingState: nil,
 		localTx:      newTxSet(),
-		events:       eventMux.Subscribe(ChainHeadEvent{}, RemovedTransactionEvent{}),
+		events:       eventMux.Subscribe(ChainHeadEvent{}, GasPriceChanged{}, RemovedTransactionEvent{}),
...
```
And also because we added an event to listen for gasprice changes our event loop needs to similarly needs a gaspricechanged section

```
...
+		//re-added gas price change case
+		case GasPriceChanged:
+			pool.mu.Lock()
+			pool.minGasPrice = ev.Price
+			pool.mu.Unlock()
```
