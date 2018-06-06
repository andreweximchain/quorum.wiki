# Reactivating gasPrice in transactions
Note:
The changes should be iterative starting from a fresh version v1.2.1 of Eximchain/quorum.
Things to look at:
To start we should figure out how quorum initially took out gas pricing, and a basic outline of all the changes made can be found in jpmorganchase/quorum commit "9bb4635f708855001fa2a5bfebf66b7e98c0035d". Roughly put, jpmorganchase really went the extra mile in disabling gaspricing by not only in the construction of transactions but put additional case statements peppered throughout to ensure that any transaction with gasPricing cannot go through.

That being said, now we first want to know where the raw transaction is initially constructed, and make sure that the default behavior of setting gasPrice is set to 0.

We can find rawTx which is the construction of the transaction in accounts/abi/bind/base.go

Already we can see that gasPricing was set to nil so we'll change that back to reflect gasPrice.

As shown in accounts/abi/bind/base.go:

```
 	if contract == nil {
+		rawTx = types.NewContractCreation(nonce, value, gasLimit, gasPrice, input)
-		rawTx = types.NewContractCreation(nonce, value, gasLimit, nil, input)
 	} else {
+		rawTx = types.NewTransaction(nonce, c.address, value, gasLimit, gasPrice, input)
-		rawTx = types.NewTransaction(nonce, c.address, value, gasLimit, nil, input)
 	}
```
Now, we then want to also check functions NewContractCreation, and NewTransaction to make sure it can handle the parameter gasPrice.
We simply then look for where these functions are defined.
Which is in core/types/transaction.go
where we find the function NewTransaction is what is used to construct the transactions.

```
func NewTransaction(nonce uint64, to common.Address, amount, gasLimit, gasPrice *big.Int, data []byte) *Transaction {
	if len(data) > 0 {
		data = common.CopyBytes(data)
	}
	d := txdata{
		AccountNonce: nonce,
		Recipient:    &to,
		Payload:      data,
		Amount:       new(big.Int),
		GasLimit:     new(big.Int),
		Price:        new(big.Int),
		R:            new(big.Int),
		S:            new(big.Int),
	}
	if amount != nil {
		d.Amount.Set(amount)
	}
	if gasLimit != nil {
		d.GasLimit.Set(gasLimit)
	}
	//Added the check for gaspricing
+	if gasPrice != nil {
+		d.Price.Set(gasPrice)
+	}
	return &Transaction{data: d}
}
```
Here we then add back the check for gasPrice, so our gasPrice is properly being set in our raw transaction before it is sent out to other nodes or put in to the pending pool by using txpool api.