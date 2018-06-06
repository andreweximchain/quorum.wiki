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
As we can see we are returning the result of adding signedTx.


