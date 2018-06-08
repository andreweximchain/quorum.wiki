# Adding the Gas Price Oracle
Having activated gas pricing in both the transaction pool and the transactions themselves, we still have one more thing left to do. Remember how in our txpool we had a pool.minGasPrice?
Well we need a way of somehow updating that and setting the minimum price.
Enter the GPO, or gas price oracle. This is how the nodes are able to know what prices blockmakers are setting, and this also dictates some of the gas pricing behavior blockmakers have. But to change it we have to trigger the GasPriceChanged event.

However, lets first add the gpo back in to the EthApiBackend Struct inside the eth/api_backend.go
Also, to do this we need to copy over the geth v1.5.0 github.com/ethereum/go-ethereum/eth/gasprice package to our repository, and furthermore we are adding the gpo section here so we have an interface that can work with it.
```
...
 type EthApiBackend struct {
 	eth *Ethereum
+	//added the gasprice oracle back in --andrew
+	gpo *gasprice.GasPriceOracle
 }
...
```
Having done that we can now modify our SuggestPrice api func
```
...
 func (b *EthApiBackend) SuggestPrice(ctx context.Context) (*big.Int, error) {
-	return big.NewInt(0), nil
+	//set back the suggested gas pricing --andrew
+	return b.gpo.SuggestPrice(), nil
 }
...
```
Great now we have access to a gasprice oracle, and we also have it suggesting prices.
Now in our backend we also need add a few more things again because we now have the GPO specific configurations we need to add.

```
...
 
+	GpoMinGasPrice          *big.Int
+	GpoMaxGasPrice          *big.Int
+	GpoFullBlockRatio       int
+	GpobaseStepDown         int
+	GpobaseStepUp           int
+	GpobaseCorrectionFactor int
+
...
```
Furthermore we need to set the default parameters in our constructor 
```
...
+	gpoParams := &gasprice.GpoParams{
+		GpoMinGasPrice:          config.GpoMinGasPrice,
+		GpoMaxGasPrice:          config.GpoMaxGasPrice,
+		GpoFullBlockRatio:       config.GpoFullBlockRatio,
+		GpobaseStepDown:         config.GpobaseStepDown,
+		GpobaseStepUp:           config.GpobaseStepUp,
+		GpobaseCorrectionFactor: config.GpobaseCorrectionFactor,
+	}
+	//added the gas price oracle back in. --andrew
+	gpo := gasprice.NewGasPriceOracle(eth.blockchain, chainDb, eth.eventMux, gpoParams)
+	eth.apiBackend = &EthApiBackend{eth, gpo}
...
```