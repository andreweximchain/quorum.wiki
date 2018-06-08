# Reactivating gasPrice in transactions
Note:
The changes should be iterative starting from a fresh version v1.2.1 of Eximchain/quorum.
Things to look at:
To start, we should figure out how quorum initially took out gas pricing. A basic outline of all the changes made can be found in jpmorganchase/quorum commit "9bb4635f708855001fa2a5bfebf66b7e98c0035d". Roughly put, jpmorganchase really went the extra mile in disabling gasPricing by not only with the construction of transactions but by peppering additional case statements throughout, ensuring that any transaction with any amount of gasPricing cannot go through.

To start, we want to know where the raw transaction is initially constructed, and make sure the default gasPrice in the raw transaction is not being set to 0.

We can then understand that rawTx in accounts/abi/bind/base.go is the transaction that is being constructed to be then signed and sent to the txpool. 

Already we can see that gasPrice was set to nil so we'll change that back to be equal to the value of gasPrice.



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
Now, we then want to also check functions NewContractCreation and NewTransaction to make sure the functions can  handle the parameter gasPrice properly.

We look for where these functions are defined in core/types/transaction.go
where we find the function NewTransaction is used to construct the transactions.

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
		Price:        new(big.Int).Set(gasPrice),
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

We then add back the check for gasPrice, so our gasPrice is properly being set in our raw transaction before it is sent out to other nodes or put in to the pending pool by using txpool api. Also, this serves as an example of how the jpmorgan group initially went out of their way to make sure gasPrice did not work. It was enough to set gasPrice parameter to nil they also went ahead and deleted the gasPrice check. 

Another place we need to look out for is the api for our transactions because the initial Quorum changes made sure to even in the go api to ensure gasPrice of 0 we need to absolutely make sure that it is not being set to 0 there too.
so in common/registrar/ethreg/api.go:
We need to first add variable price back in to our Transact function
```
...
 		gas              *big.Int
+		price            *big.Int
 		data             []byte
...
```
Make sure it being used properly
```
...
+	if len(gasPriceStr) == 0 {
+		price = big.NewInt(10000000000000)
+	} else {
+		price = common.Big(gasPriceStr)
+	}
...
```
Then make sure in the contractCreation again that nil isn't being passed through but the price we just set.
```
...
if contractCreation {
-		tx = types.NewContractCreation(nonce, value, gas, nil, data)
+		tx = types.NewContractCreation(nonce, value, gas, price, data)
 	} else {
-		tx = types.NewTransaction(nonce, to, value, gas, nil, data)
+		tx = types.NewTransaction(nonce, to, value, gas, price, data)
 	}
...
```