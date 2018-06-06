# Welcome to the quorum wiki!

Any significant changes made from the base release version of Eximchain/Quorum will be discussed here.
The purpose of these changes is to be able to use gas pricing in Quorum.

## Things we'll go over:

* Re-activating gasPriced Transactions
* Adding transactions to the txpool, and approving transactions in the txpool
* Re-activating the gas price oracle also known as the GPO
* Testing and debugging
* Lifecycle of a transaction

## Additional details
For the most part, blockmakers don't need changes because Quorum does a pretty good job of leaving the base go packages from geth alone and separates from the changes they add. Most of the work went into making sure to revert the correct changes because our release version of quorum is based off an older version of quorum which is based on geth v1.5.0. Things that probably need looking into are further decoupling Quorum changes from geth in a way the two packages can still work.

## TODO's
Finish documentation
Check to make sure private transactions still work
