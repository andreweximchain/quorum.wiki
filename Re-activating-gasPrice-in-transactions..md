# Reactivating gasPrice in transactions
Things to look at:
When generating your rawTx make sure gasPrice is not set to nil.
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
Next we want to make sure we have the proper gaspricing flags for use in the cli of the blockmaker which will allow us to set the minimum gasPrice we can accept later in the txpool.
To do this we have to first re-add our flags in cmd/utils/flags.go:

```
	GasPriceFlag = cli.StringFlag{
		Name:  "gasprice",
		Usage: "Minimal gas price to accept for mining a transaction",
		Value: common.Big0.String(),
	}
```
Now in cmd/geth/main.go we can use the flag we added
```
...
 		utils.EtherbaseFlag,
		utils.GasPriceFlag,
 		utils.AutoDAGFlag,
...
```
Next we need to make sure that our ethConf data structure can actually accommodate gasPricing
as we can see in again in cmd/utils/flags.go
that the previous version of ethConf is set to equal a version of eth.Config that does not
have the GasPrice variable as part of its struct.
So for now we simply we re-add that part of the struct back in.
```
 		ForceJit:                ctx.GlobalBool(VMForceJitFlag.Name),
+ 		GasPrice:                common.String2Big(ctx.GlobalString(GasPriceFlag.Name)), 
```
Obviously, now we will run in to some issues compiling this code because we still have not modified our original config struct.
We can find the struct declaration in eth/backend.go, and add the following 
```
...
	EnableJit bool
	ForceJit  bool
+	GasPrice  *big.Int
...
```
