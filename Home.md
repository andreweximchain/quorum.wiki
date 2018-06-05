# Welcome to the quorum wiki!

Any significant changes made from the base release version of Eximchain/Quorum we will discuss here.
The point of the changes is to be able to use gas pricing in Quorum.

## Things we'll go over:

* Re-activating gasPriced Transactions
* Adding transactions to the txpool, and approving things in the txpool
* Re-activating the gas price oracle also known as the GPO
* Testing and debugging
* Lifecycle of a transaction

## Additional details
For, the most part blockmakers didn't need changes because Quorum did a pretty good job of leaving the base go packages for geth alone and separated from the things they added. Most of the work went in to making sure to revert the correct changes because our release version of quorum is based off an older version of quorum which is based on geth v1.5.0. Things that probably need looking in to are further decoupling Quorum changes from geth in a way the two packages can still work. Most of the time spent on this project was spent getting the testing environment ready and set up, as well as, sifting through old commits of Quorum to find the changes that were made when gas pricing was first deactivated and reviewing the changes.

## TODO's
Finish documentation
Check to make sure private transactions still work
