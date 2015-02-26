#Private Assets

In order to change the current (FIM 0.4 is based on 1.4.12) FIM/NXT AE implementation to enable for Private Assets that support a custom fee paid per order and per trade to the asset issuer. And which allows the asset issuer to control who can trade, transfer or receive the asset. 
The following changes need to be made.

#What are Private Assets?

A private asset is an asset designed for use in financial institutions. The control of who can buy. sell, transfer or receive the asset is with the asset issuer. The asset issuer can at any time add or remove accounts to the list of 'allowed' accounts. The fee paid for placing orders and for each trade can be set by the asset issuer as a percentage of the order or trade sum and this fee will be paid to the asset issuer.

#AE Background

An asset is issued by sending a `SUBTYPE_COLORED_COINS_ASSET_ISSUANCE` transaction which collects the required fields and stores those in the "asset" table in the database.

```SQL
CREATE TABLE IF NOT EXISTS asset (db_id IDENTITY, id BIGINT NOT NULL, account_id BIGINT NOT NULL, 
name VARCHAR NOT NULL, description VARCHAR, quantity BIGINT NOT NULL, decimals TINYINT NOT NULL, 
height INT NOT NULL)
```

Since we want to distinguish between private and public assets and since we want to allow the setting of a fixed price per order to be paid to the asset issuer and since we want to set a percentage of each trade to be paid to the asset issuer, some changes to the database schema are required.

Since an asset will remain private for ever there is no need to build in any form of versioning (like is required for the adjustable order fee and trade fee percentage) and thus can be stored in the non-versioned asset table. A `TINYINT` type field added to the asset table is sufficient.

```SQL
ALTER TABLE asset ADD COLUMN IF NOT EXISTS type TINYINT NOT NULL
```

And since the existing rows cannot have a NULL value update them to.

```SQL
UPDATE asset SET type = 0
```

We can interpret a type value of 0 as public and a type value of 1 as a private asset. Later on this type field can be used to add other asset types.

While Asset definitions are stored in the asset table, asset balances are stored in the account_asset table (which is a versioned entity type table). 

```SQL
CREATE TABLE IF NOT EXISTS account_asset (db_id IDENTITY, account_id BIGINT NOT NULL, 
asset_id BIGINT NOT NULL, quantity BIGINT NOT NULL, unconfirmed_quantity BIGINT NOT NULL, 
height INT NOT NULL, latest BOOLEAN NOT NULL DEFAULT TRUE)
```

#Asset Issuance Transaction

The asset issuance transaction lives at `n.T.C.ASSET_ISSUANCE` and is a decendant class of `TransactionType` which is in the file `TransactionType.java`. `TransactionType` instances define the behavior of what happens when a transaction becomes unconfirmed, confirmed or becomes unapplied (removed).

##TransactionType Methods

This is an overview of the various `TransactionType` methods and what they are supposed to do.

<table>
<tr><td>Method</td><td>Description</td></tr>
<tr><td>applyUnconfirmed</td><td>Called from TransactionImpl.applyUnconfirmed.<br><br>Which is called from `nxt.BlockchainProcessorImpl.accept(BlockImpl)` and from `nxt.TransactionProcessorImpl.processTransaction(UnconfirmedTransaction)`.
<br><br>
What it does:<br>
a. Ensure amount + fee + possible pool deposit are lower than sender balance<br>
b. Change the sender unconfirmed balance (senderAccount.addToUnconfirmedBalanceNQT(-totalAmountNQT);)<br>
c. Call nxt.TransactionType. applyAttachmentUnconfirmed(Transaction, Account)<br>
d. If c. fails, undo the change made in b.</td></tr>
<tr><td>applyAttachmentUnconfirmed</td><td>User defined method. For the asset issuance instance this method only returns true.

<tr><td>apply</td><td>
Update the sender and recipient confirmed and unconfirmed balance.<br><br>
What it does:<br><br>
a. Subtract amount + fee from sender balance<br>
b. Add amount to recipient balance<br>
c. call nxt.TransactionType.applyAttachment( Transaction, Account, Account)<br>
</td></tr>
<tr><td>applyAttachment</td><td>User defined method. <br><br>
What it does: (for asset issuance)<br>
Create the asset in the database (Asset.addAsset(transaction, attachment);)<br>
Assign the asset balance to the sender account</td></tr>
</table>

#Enforcing Private Status

In order to enforce the private setting of an asset which means the accounts allowed to place buy orders, sell orders and to transfer the asset must be on a white list we must adjust the respective TransactionType's for those actions. 

Transactions are deemed valid if a call to `TransactionType.validateAttachment(Transaction transaction)` does not throw an error. `TransactionType.validateAttachment` is called on it's turn from `TransactionImpl.validate()` and that is called from `nxt.BlockchainProcessorImpl.pushBlock(BlockImpl)` and `nxt.BlockchainProcessorImpl.scan(int, boolean)` among others.

Before the test in `TransactionType.validateAttachment` there is the call to  `TransactionType.applyAttachmentUnconfirmed()` which validates the unconfirmed status of this transaction and is called when the transaction is first received from other peers as an unconfirmed transaction (`nxt.TransactionProcessorImpl.processTransaction(UnconfirmedTransaction)`) and when a new block is received from a peer (the transaction is within that new block).

These list the various involved implementation classes.

<table>
<tr><td>Capability</td><td>Implementation</td></tr>
<tr><td>Transfer asset</td><td>Assets are transfered from one account to another through the n.T.C.ASSET_TRANSFER transaction type.<br><br>
How to enforce:<br>
sender must be on whitelist<br>
recipient must be on whitelist</td></tr>
<tr><td>Place buy order</td><td>Buy orders are created by sending a n.T.C.BID_ORDER_PLACEMENT transaction.<br><br>

How to enforce:<br>
sender must be on whitelist</td></tr>
<tr><td>Place sell order</td><td>Sell orders are created by sending a n.T.C.ASK_ORDER_PLACEMENT transaction<br><br>
How to enforce:<br>
sender must be on whitelist</td></tr>
<tr><td>Cancel buy order</td><td>This can remain as is since normal rules can remain</td></tr>
<tr><td>Cancel sell order</td><td>This can remain as is since normal rules can remain</td></tr>
</table>

#Private Asset Allowed Accounts

Per private asset there must be a list of whitelisted accounts. Accounts on this list are allowed to transfer, receive, buy and sell the private asset. The list in its physical form will be a versioned entity (NXT core component) database table that holds entries saying which account is or is not whitelisted for which asset and at what height.

```SQL
CREATE TABLE IF NOT EXISTS private_asset_account (db_id IDENTITY, account_id BIGINT NOT NULL, 
asset_id BIGINT NOT NULL, allowed BOOLEAN NOT NULL DEFAULT TRUE, height INT NOT NULL, 
latest BOOLEAN NOT NULL DEFAULT TRUE)
```

Since accounts can be whitelisted AND blacklisted it basically becomes possible for the asset issuer to lock the assets in each individual account. If this sounds like a centralized solution its because it is meant for private assets to give the centralized control to the asset issuer, hence the name private assets.

Preventing new orders from being created and new transfers from being allowed is relatively easy, simply look in the private_asset_account table and see if the account is allowed to do that at the current height. 

A harder question is what to do with existing orders from an account that is being blacklisted? Probably the simplest solution is to cancel all open orders at the time of blacklisting the account. Doing things this way allows making use of the rollback features in `nxt.db.DerivedDbTable` (which basically means to restore all orders when a chain reorg pops off the Blacklist Account transaction).

The logic that needs to be applied upon blacklisting accounts is similar as that in both `n.T.C.ASK_ORDER_CANCELLATION.applyAttachment(Transaction, Account, Account)` and `n.T.C.BID_ORDER_CANCELLATION.applyAttachment(Transaction, Account, Account)`.

#Custom Order Fee

Another requirement is that the asset issuer can set a fixed order fee/price that has to be paid from the account placing the order to the issuer. The standard fee that applies to all transactions and which is paid to the block forger remains as is. Only the extra costs are paid to the asset issuer.

To prevent an account holder from placing an order while not being aware of either the added order costs or of changed order costs the added order cost amount has to be provided by the order placer. The rule here should be that in order for your order placement to be valid it must provide a higher or the same amount of 'cost' as is currently stored on the chain. This can be enforced at the API level where a new transaction simply isn't created if the above rule is not full filled.

The locking of funds from the order placer should take place at `n.T.C.ASK_ORDER_PLACEMENT.applyAttachmentUnconfirmed()` and `n.T.C.BID_ORDER_PLACEMENT.applyAttachmentUnconfirmed()`

The actual transfer of funds from the order placer to the asset issuer should take place in `n.T.C..ASK_ORDER_PLACEMENT.applyAttachment()` and `n.T.C..BID_ORDER_PLACEMENT.applyAttachment()`

And finally clean up after locking of funds because of added unconfirmed and going to state removed unconfirmed must take place in `n.T.C..ASK_ORDER_PLACEMENT.undoAttachmentUnconfirmed()` and `n.T.C.BID_ORDER_PLACEMENT.undoAttachmentUnconfirmed()`

##Order Fee Sample

In this sample a user enters a buy order for 10 assets at 2 FIM each, currently the order fee is set at 1%. He pays the standard 0.1 FIM transaction fee plus 1% of the order total (10 * 2 = 20 order total) which is 0.2 FIM. 
So in total he requires 20.3 FIM. And 0.2 FIM is paid to the asset issuer.

#Custom Trade Fee

Another requirement is that a custom changeable fee (as percentage) can be set for each trade. 

This works by taking a percentage of the asset the buyer receives in a trade and give it to the asset issuer. A part of the FIM the seller receives is also given to the asset issuer.

The actual transfer of assets for FIM takes place in the `nxt.Order.matchOrders(long)` method and it's here where the transfer of the trade percentage from to the buyer or seller to the asset issuer takes place.

_This feature can be skipped for this iteration. In a next stadium this will be added._

#Storing Private Asset Details

The order fee and trade fee for an asset must be stored in the database and must be inserted and updated in that database.

Inserting and updating the order and trade fees is done through a new transaction type.

A single transaction type can be used to set both the order fee and trade fee, that transaction will then update the `private_asset` database table.

The `private_asset` table will be a versioned table (various entries for various block heights) and contains order fee percentage and trade fee percentage.

```SQL
CREATE TABLE IF NOT EXISTS private_asset (db_id IDENTITY, asset_id BIGINT NOT NULL,
order_fee_percentage INT NOT NULL, trade_fee_percentage INT NOT NULL, height INT NOT NULL, 
latest BOOLEAN NOT NULL DEFAULT TRUE)
```

The percentages are stored as `INTEGER` types to avoid any floating point calculation issues working with percentages later on.

The allowed values for order and trade fee range from 0.000001 % to  2000% the 2000 % upper limit has to do with the maximum size of an `INT` when stored in the database . The table below depicts what values represent what percentages.

<table>
<tr><td>Percentage</td><td>Percentage (as stored on disk)</td></tr>
<tr><td>2000 %</td><td>2,000,000,000</td></tr>
<tr><td>100 %</td><td>100,000,000</td></tr>
<tr><td>10 %</td><td>10,000,000</td></tr>
<tr><td>1 %</td><td>1,000,000</td></tr>
<tr><td>0.5 %</td><td>500,000</td></tr>
<tr><td>0.1 %</td><td>100,000</td></tr>
<tr><td>0.001 %</td><td>1,000</td></tr>
<tr><td>0.00001 %</td><td>10</td></tr>
<tr><td>0.000001 %</td><td>1</td></tr>
</table>

To calculate the amount of NQT or the QNT of an asset apply the following formula.

* **(AMOUNT / 100,000,000) * PERCENTAGE = SHARE**

##Sample calculations:

Get 5% (5,000,000) from order total of 100 FIM<br>
&nbsp;&nbsp;&nbsp;&nbsp;10,000,000,000 NQT / 100,000,000 gives 100 FIM<br>
&nbsp;&nbsp;&nbsp;&nbsp;100 * 5,000,000 gives 500,000,000 NQT<br>
&nbsp;&nbsp;&nbsp;&nbsp;500,000,000 NQT equal's 5 FIM<br>

Get 0.0001% (100) from order total of 100 FIM.<br>
&nbsp;&nbsp;&nbsp;&nbsp;10,000,000,000 NQT / 100,000,000 gives 100<br>
&nbsp;&nbsp;&nbsp;&nbsp;100 * 100 gives 10,000 NQT<br>
&nbsp;&nbsp;&nbsp;&nbsp;10,000 NQT equals 0,0001 FIM<br>

#Conclusion

In order to implement private assets we need to perform the following tasks.

1. Add type field to asset table (set all existing asset types to 0) private assets shall be known as type=1
  - Create private_asset table
  - Create UNIQUE INDEX on private_asset -> asset_id, height
  - CREATE UNIQUE INDEX IF NOT EXISTS asset_id_height_idx ON private_asset (asset_id, height DESC)
2. Create private_asset_account table
  - Create UNIQUE INDEX on private_asset_account -> asset_id, account_id & height
3. nxt.Asset
  - Add byte getType()
  - Change all other methods to start accepting the type field but do so within PrivateAsset.isEnabled() tests
3. nxt.http.IssueAsset
  - Add support for type parameter
4. nxt.Attachment.ColoredCoinsAssetIssuance
  - Add byte getType()
  - Add support for type field
5. Create nxt.PrivateAsset
  - add field privateAssetTable which is a VersionedEntityDbTable - this is linked to private_asset table
  - add field privateAssetAccountsTable which is also a VersionedEntityDbTable - this is linked to private_asset_account table
  - add method calculateOrderFeeNQT(asset_id, quantityQNT, priceNQT)
6. nxt.http.PlaceAskOrder
  - Add orderFeeNQT field
    - This must be more or equal to the fee that must be paid to the asset issuer
7. nxt.http.PlaceBidOrder
  - Add orderFeeNQT field
    - This must be more or equal to the fee that must be paid to the asset issuer
8. nxt.TransactionType.ColoredCoins.ASK_ORDER_PLACEMENT
  - change applyAttachmentUnconfirmed()
    - ensure FIM balance is sufficient for pool deposit + fee + extra order fee
    - lock extra order fee (see nxt.TransactionType.applyUnconfirmed)
  - change applyAttachment()
    - transfer the extra order fee from the sender to the asset issuer
    - ensure the receiver exists!
9. nxt.TransactionType.ColoredCoins.BID_ORDER_PLACEMENT
  - change applyAttachmentUnconfirmed()
    - ensure FIM balance is sufficient for pool deposit + fee + extra order fee
    - lock extra order fee (see nxt.TransactionType.applyUnconfirmed)
  - change applyAttachment()
    - transfer the extra order fee from the sender to the asset issuer
    - ensure the receiver exists!
10. Create nxt.MofoTransactions.PRIVATE_ASSET_ADD_ACCOUNT
  - implement isDuplicate
  - implement validateAttachment
  - implement applyAttachment
    - calls PrivateAsset.addAccount
11. Create nxt.MofoTransactions.PRIVATE_ASSET_REMOVE_ACCOUNT
  - implement isDuplicate
  - implement validateAttachment
  - implement applyAttachment
    - calls PrivateAsset.removeAccount
12. Create nxt.MofoTransactions.PRIVATE_ASSET_SET_FEE
  - implement isDuplicate
  - implement validateAttachment
  - implement applyAttachment
    - calls PrivateAsset.setFee
13. Create nxt.MofoAttachments.PrivateAssetAddAccountAttachment
  - property asset_id
  - property account
14. Create nxt.MofoAttachments.PrivateAssetRemoveAccountAttachment
  - property asset_id
  - property account
15. Create nxt.MofoAttachments.PrivateAssetSetFeeAttachment
  - property asset_id
  - property order_fee
  - property trade_fee 

#Test Plan 

Create tests after implementation.