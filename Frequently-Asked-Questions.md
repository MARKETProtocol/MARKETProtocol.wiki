* What is a derivative?
* Are you a decentralized exchange?
> No, MARKET is a protocol to enable the trading of decentralized derivative like contracts.  Third parties will write the application layers on top of the protocol and we hope to create an API layer to facilitate this as well. 
* Who will host MARKET's order books?
> Third party order book hosts, called nodes will be provided with an API that easy allows them to host an order book.  Nodes, in turn may charge fees for the services they provide.  These fee's are not determined by MARKET and are set directly by the node.
* Does MARKET charge a fee to use the protocol?
> MARKET doesn't charge any fees.  Nodes however may set a fee for their services of hosting order books.
* How is the needed collateral for an open position calculated?
> All positions are always fully collateralized, meaning the maximum possible loss for a position is the required amount of collateral to open that position. For a buyer, the maximum possible loss is calculated as the price of the trade minus the `PRICE_FLOOR` times the qty transacted.  Conversely, if you are opening a short position the maximum loss is calculated as `PRICE_CAP` minus the price of the trade.  Upon filling an order both parties commit their respective maximum loss to the collateral pool.
* If I want to open a short position do I need to borrow the asset?
> No, there is no borrowing, fees to be paid, or locates to deal with for shorting.  Due to the unique nature of our derivative like contracts, a trader is able to open a short position without owning the underlying asset.  This is similar to how financial futures work, where a seller of the SP500 futures, doesn't need to own, locate, or borrow the SP500 in order to gain the short price exposure to the SP500.
* When is my collateral returned to me and able to be withdrawn?
> Collateral is credited to a users address and able to be withdrawn upon expiration of the contract or if the user trades out of their open position.  For instance, if a trader holding a long open position, sells to close out that position prior to expiration, they will immediately be able to withdraw the collateral associated (plus or minus any profit or loss) with their trade.
* What happens if I hold an open position through contract expiration?
> Upon expiration, the contract will reach a settlement price via the agreed upon oracle solution.  At this point, all funds will be able to be withdrawn for all open positions.  The amount of collateral that is credited back to the user will be determined by their execution price and the settlement price of the contract.  Note, that there will probably be some short delay between contract expiration and the settlement period to allow for disputes to be raised.
* When I trade out of an open position, how is my profit or loss allocated?
* Can a contract be created based on a different blockhain or off chain asset?
* Why did MARKET choose to use the Ethereum blockchain?
* Do you have a white paper available?
* How will disputes be resolved?
* Are you hiring?
* How do I get involved?

