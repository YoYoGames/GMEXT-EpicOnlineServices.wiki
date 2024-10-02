<a id="top"></a>

# **Ecom**

**Epic Online Services Interface:** [Ecom](https://dev.epicgames.com/docs/api-ref/interfaces/ecom)

The Ecom module gives developers using Epic Online Services the ability to interact with the Epic Games Store. With this interface, you can manage products ranging from full games and downloadable content (DLC) to virtual goods and in-game currency. This includes making offers, completing purchase transactions, verifying ownership, and redeeming purchased items.

## Functions

These are the functions of the Ecom module:

* [EpicGames_Ecom_QueryOwnership](ecom#epicgames_ecom_queryownership)
* [EpicGames_Ecom_QueryOwnershipBySandboxIds](ecom#epicgames_ecom_queryownershipbysandboxids)
* [EpicGames_Ecom_QueryOwnershipToken](ecom#epicgames_ecom_queryownershiptoken)
* [EpicGames_Ecom_QueryEntitlements](ecom#epicgames_ecom_queryentitlements)
* [EpicGames_Ecom_QueryEntitlementToken](ecom#epicgames_ecom_queryentitlementtoken)
* [EpicGames_Ecom_QueryOffers](ecom#epicgames_ecom_queryoffers)
* [EpicGames_Ecom_Checkout](ecom#epicgames_ecom_checkout)
* [EpicGames_Ecom_RedeemEntitlements](ecom#epicgames_ecom_redeementitlements)
* [EpicGames_Ecom_GetLastRedeemedEntitlementsCount](ecom#epicgames_ecom_getlastredeemedentitlementscount)
* [EpicGames_Ecom_CopyLastRedeemedEntitlementByIndex](ecom#epicgames_ecom_copylastredeemedentitlementbyindex)
* [EpicGames_Ecom_GetEntitlementsCount](ecom#epicgames_ecom_getentitlementscount)
* [EpicGames_Ecom_GetEntitlementsByNameCount](ecom#epicgames_ecom_getentitlementsbynamecount)
* [EpicGames_Ecom_CopyEntitlementByIndex](ecom#epicgames_ecom_copyentitlementbyindex)
* [EpicGames_Ecom_CopyEntitlementByNameAndIndex](ecom#epicgames_ecom_copyentitlementbynameandindex)
* [EpicGames_Ecom_CopyEntitlementById](ecom#epicgames_ecom_copyentitlementbyid)
* [EpicGames_Ecom_GetOfferCount](ecom#epicgames_ecom_getoffercount)
* [EpicGames_Ecom_CopyOfferByIndex](ecom#epicgames_ecom_copyofferbyindex)
* [EpicGames_Ecom_CopyOfferById](ecom#epicgames_ecom_copyofferbyid)
* [EpicGames_Ecom_GetOfferItemCount](ecom#epicgames_ecom_getofferitemcount)
* [EpicGames_Ecom_CopyOfferItemByIndex](ecom#epicgames_ecom_copyofferitembyindex)
* [EpicGames_Ecom_CopyItemById](ecom#epicgames_ecom_copyitembyid)
* [EpicGames_Ecom_GetOfferImageInfoCount](ecom#epicgames_ecom_getofferimageinfocount)
* [EpicGames_Ecom_CopyOfferImageInfoByIndex](ecom#epicgames_ecom_copyofferimageinfobyindex)
* [EpicGames_Ecom_GetItemImageInfoCount](ecom#epicgames_ecom_getitemimageinfocount)
* [EpicGames_Ecom_CopyItemImageInfoByIndex](ecom#epicgames_ecom_copyitemimageinfobyindex)
* [EpicGames_Ecom_GetItemReleaseCount](ecom#epicgames_ecom_getitemreleasecount)
* [EpicGames_Ecom_CopyItemReleaseByIndex](ecom#epicgames_ecom_copyitemreleasebyindex)
* [EpicGames_Ecom_GetTransactionCount](ecom#epicgames_ecom_gettransactioncount)
* [EpicGames_Ecom_Transaction_GetTransactionIdByIndexTransaction](ecom#epicgames_ecom_transaction_gettransactionidbyindextransaction)
* [EpicGames_Ecom_Transaction_GetEntitlementsCountByIndexTransaction](ecom#epicgames_ecom_transaction_getentitlementscountbyindextransaction)
* [EpicGames_Ecom_Transaction_GetEntitlementsCountByIdTransaction](ecom#epicgames_ecom_transaction_getentitlementscountbyidtransaction)
* [EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIndexTransaction](ecom#epicgames_ecom_transaction_copyentitlementbyindexbyindextransaction)
* [EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIdTransaction](ecom#epicgames_ecom_transaction_copyentitlementbyindexbyidtransaction)

## Structs

These are the structs in the Ecom module:

* [Entitlement](ecom#entitlement)
* [CatalogOffer](ecom#catalogoffer)
* [CatalogItem](ecom#catalogitem)
* [KeyImageInfo](ecom#keyimageinfo)
* [CatalogRelease](ecom#catalogrelease)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_QueryOwnership

**Epic Online Services Function:** [EOS_Ecom_QueryOwnership](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-query-ownership)

This function queries the ownership status for a given list of catalog item IDs defined with Epic Online Services.
This data will be cached for a limited time and retrieved again from the backend when necessary.
Depending on the number of catalog item IDs passed, the SDK splits the query into smaller batch requests to the backend and aggregates the result.

> [!NOTE]
>
>  If one of the request batches fails, no data is cached and the entire query is marked as failed.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_QueryOwnership(user, CatalogItemIds, catalogNamespace)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership to query|
|CatalogItemIds|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of Catalog Item IDs to check for ownership|
|catalogNamespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Optional product namespace, if not the one specified during initialisation|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_QueryOwnership"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership was queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_QueryOwnershipBySandboxIds

**Epic Online Services Function:** [EOS_Ecom_QueryOwnershipBySandboxIds](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-ownership-by-sandbox-ids)

This function queries the ownership status of all catalog item IDs under the given list of Sandbox IDs defined with Epic Online Services.
This data will be cached for a limited time and retrieved again from the backend when necessary.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_QueryOwnershipBySandboxIds(user, SandboxIds)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership to query.|
|SandboxIds|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of Sandbox IDs to check for ownership.|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_QueryOwnershipBySandboxIds"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership was queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_QueryOwnershipToken

**Epic Online Services Function:** [EOS_Ecom_QueryOwnershipToken](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-ownership-token)

This function queries the ownership status for a given list of catalog item IDs defined with Epic Online Services.
The data is returned via the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) in the form of a signed JWT that should be verified by an external backend server using a public key for authenticity.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_QueryOwnershipToken(user, CatalogItemIds)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership token you want to query|
|CatalogItemIds|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of Catalog Item IDs to check for ownership, matching in number to the CatalogItemIdCount|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_QueryOwnershipToken"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership token was queried|
|ownership_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Ownership token containing details about the catalog items queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_QueryEntitlements

**Epic Online Services Function:** [EOS_Ecom_QueryEntitlements](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-entitlements)

This function queries the entitlement information defined with Epic Online Services.

A set of entitlement names can be provided to filter the set of entitlements associated with the account.
This data will be cached for a limited time and retrieved again from the backend when necessary.
Depending on the number of entitlements passed, the SDK splits the query into smaller batch requests to the backend and aggregates the result.

> [!NOTE]
>
>  If one of the request batches fails, no data is cached and the entire query is marked as failed.

Use [EpicGames_Ecom_CopyEntitlementByIndex](ecom#epicgames_ecom_copyentitlementbyindex), [EpicGames_Ecom_CopyEntitlementByNameAndIndex](ecom#epicgames_ecom_copyentitlementbynameandindex), and [EpicGames_Ecom_CopyEntitlementById](ecom#epicgames_ecom_copyentitlementbyid) to get the entitlement details.
Use [EpicGames_Ecom_GetEntitlementsByNameCount](ecom#epicgames_ecom_getentitlementsbynamecount) to retrieve the number of entitlements with a specific entitlement name.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_QueryEntitlements(user, EntitlementNames, bIncludeRedeemed)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlements you want to retrieve|
|EntitlementNames|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|An array of entitlement names that you want to check|
|bIncludeRedeemed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, entitlements that have been redeemed will be included in the results|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_QueryEntitlements`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement was queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_QueryEntitlementToken

**Epic Online Services Function:** [EOS_Ecom_QueryEntitlementToken](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-entitlement-token)

This function queries the entitlement verification status defined with Epic Online Services.

An optional set of entitlement names can be provided to filter the set of entitlements associated with the account.
The data is returned via the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) in the form of a signed JWT that should be verified by an external backend server using a public key for authenticity.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_QueryEntitlementToken(user, EntitlementNames)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose Entitlements you want to retrieve|
|EntitlementNames|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|An array of Entitlement Names that you want to check|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_QueryEntitlementToken"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement was queried|
|entitlement_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Entitlements token containing details about the catalog items queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_QueryOffers

**Epic Online Services Function:** [EOS_Ecom_QueryOffers](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-offers)

This function queries for a list of catalog offers defined with Epic Online Services.
This data will be cached for a limited time and retrieved again from the backend when necessary.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_QueryOffers(user, OverrideCatalogNamespace)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer to query|
|OverrideCatalogNamespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If not provided then the SandboxId is used as the catalog namespace|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_QueryOffers"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer was queried; needed for localisation of Catalog Item (Item) description text and pricing information|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_Checkout

**Epic Online Services Function:** [EOS_Ecom_Checkout](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-checkout)

This function initiates the purchase flow for a set of offers. The [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) is triggered after the purchase flow.

On success, the set of entitlements that were unlocked will be cached.
On success, a Transaction ID will be returned. The Transaction ID can be used with the `EpicGames_Ecom_Transaction_*` functions to retrieve the entitlements rewarded by the purchase.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_Checkout(user, Entries, OverrideCatalogNamespace)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is making the purchase|
|Entries|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of strings, each containing the details of a single offer|
|OverrideCatalogNamespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog namespace will be the current Sandbox ID, unless overridden by this field|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_Checkout"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who initiated the purchase|
|transaction_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The transaction ID|
|offer_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of offer IDs|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_RedeemEntitlements

**Epic Online Services Function:** [EOS_Ecom_RedeemEntitlements](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-redeem-entitlements)

This function requests that the provided entitlement be marked redeemed. This will cause that entitlement to no longer be returned from [EpicGames_Ecom_QueryEntitlements](ecom#epicgames_ecom_queryentitlements) unless the `bIncludeRedeemed` request flag is set to `true`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_RedeemEntitlements(user, EntitlementIds)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who is redeeming Entitlements|
|EntitlementIds|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of Entitlements to redeem|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

|Key|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"EpicGames_Ecom_RedeemEntitlements"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who has redeemed entitlements|
|redeemed_entitlement_ids_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of redeemed entitlements|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetLastRedeemedEntitlementsCount

**Epic Online Services Function:** [EOS_Ecom_GetLastRedeemedEntitlementsCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-last-redeemed-entitlements-count)

This function returns the number of entitlements that were redeemed during the last [EpicGames_Ecom_RedeemEntitlements](ecom#epicgames_ecom_redeementitlements) call.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetLastRedeemedEntitlementsCount(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user for who to retrieve the last redeemed entitlements count|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyLastRedeemedEntitlementByIndex

**Epic Online Services Function:** [EOS_Ecom_CopyLastRedeemedEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-last-redeemed-entitlement-by-index)

This function fetches a redeemed entitlement ID from a given index.
Only entitlements that were redeemed during the last [EpicGames_Ecom_RedeemEntitlements](ecom#epicgames_ecom_redeementitlements) call can be copied.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyLastRedeemedEntitlementByIndex(user, RedeemedEntitlementIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose last redeemed entitlement ID is being copied|
|RedeemedEntitlementIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the last redeemed entitlement ID to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetEntitlementsCount

**Epic Online Services Function:** [EOS_Ecom_GetEntitlementsCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-entitlements-count)

This function returns the number of entitlements that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetEntitlementsCount(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user for which to retrieve the entitlement count|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetEntitlementsByNameCount

**Epic Online Services Function:** [EOS_Ecom_GetEntitlementsByNameCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-entitlements-by-name-count)

This function returns the number of entitlements with the given entitlement name that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetEntitlementsByNameCount(user, entitlementName)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user for which to retrieve the entitlement count|
|entitlementName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the entitlement to count in the cache|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyEntitlementByIndex

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-index)

This function fetches an entitlement from a given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyEntitlementByIndex(user, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement is being copied|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the entitlement to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyEntitlementByNameAndIndex

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-name-and-index)

This function fetches a single entitlement with a given Entitlement Name. The Index is used to access individual entitlements among those with the same Entitlement Name. The Index can be a value from 0 to one less than the result from [EpicGames_Ecom_GetEntitlementsByNameCount](ecom#epicgames_ecom_getentitlementsbynamecount).

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyEntitlementByNameAndIndex(user, EntitlementName, Index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement is being copied|
|EntitlementName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the entitlement to retrieve from the cache|
|Index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the entitlement within the named set to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyEntitlementById

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-id)

This function fetches the entitlement with the given ID.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyEntitlementById(user, EntitlementName)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement is being copied|
|EntitlementName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the entitlement to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetOfferCount

**Epic Online Services Function:** [EOS_Ecom_GetOfferCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-offer-count)

This function returns the number of offers that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetOfferCount(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offers are being accessed|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyOfferByIndex

**Epic Online Services Function:** [EOS_Ecom_CopyOfferByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-by-index)

This function fetches an offer from a given index. The pricing and text are localised to the provided account.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyOfferByIndex(user, OfferIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer is being copied|
|OfferIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the offer to get.|

<br>

 <br>

<br>

**Returns:**

> [CatalogOffer](ecom#catalogoffer)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyOfferById

**Epic Online Services Function:** [EOS_Ecom_CopyOfferById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-by-id)

This function fetches an offer with a given ID. The pricing and text are localised to the provided account.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyOfferById(user, OfferId)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer is being copied|
|OfferId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get.|

<br>

 <br>

<br>

**Returns:**

> [CatalogOffer](ecom#catalogoffer)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetOfferItemCount

**Epic Online Services Function:** [EOS_Ecom_GetOfferItemCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-offer-item-count)

This function fetches the number of items that are associated with a given cached offer for a local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetOfferItemCount(user, OfferId)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who made the initial request for the Catalog Offer through [EpicGames_Ecom_QueryOffers](ecom#epicgames_ecom_queryoffers)|
|OfferId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An ID that corresponds to a cached Catalog Offer (retrieved by [EpicGames_Ecom_CopyOfferByIndex](ecom#epicgames_ecom_copyofferbyindex))|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyOfferItemByIndex

**Epic Online Services Function:** [EOS_Ecom_CopyOfferItemByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-item-by-index)

This function fetches an item from a given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyOfferItemByIndex(user, OfferId, ItemIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item is being copied|
|OfferId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get the items for.|
|ItemIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get|

<br>

 <br>

<br>

**Returns:**

> [CatalogItem](ecom#catalogitem)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyItemById

**Epic Online Services Function:** [EOS_Ecom_CopyItemById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-item-by-id)

This function fetches an item with a given ID.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyItemById(user, ItemId)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item is being copied|
|ItemId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get|

<br>

 <br>

<br>

**Returns:**

> [CatalogItem](ecom#catalogitem)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetOfferImageInfoCount

**Epic Online Services Function:** [EOS_Ecom_GetOfferImageInfoCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-offer-image-info-count)

This function returns the number of images that are associated with a given cached offer for a local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetOfferImageInfoCount(user, OfferId)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer image is being accessed.|
|OfferId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get the images for.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyOfferImageInfoByIndex

**Epic Online Services Function:** [EOS_Ecom_CopyOfferByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-image-info-by-index)

This function fetches an image from a given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyOfferImageInfoByIndex(user, OfferId, ImageInfoIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer image is being copied.|
|OfferId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get the images for.|
|ImageInfoIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the image to get.|

<br>

 <br>

<br>

**Returns:**

> [KeyImageInfo](ecom#keyimageinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetItemImageInfoCount

**Epic Online Services Function:** [EOS_Ecom_GetItemImageInfoCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-item-image-info-count)

This function returns the number of images that are associated with a given cached item for a local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetItemImageInfoCount(user, ItemId)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item image is being accessed|
|ItemId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the images for.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyItemImageInfoByIndex

**Epic Online Services Function:** [EOS_Ecom_CopyItemImageInfoByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-item-image-info-by-index)

This function fetches an image from a given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyItemImageInfoByIndex(user, ItemId, ImageInfoIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item image is being copied|
|ItemId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the images for|
|ImageInfoIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the image to get|

<br>

 <br>

<br>

**Returns:**

> [KeyImageInfo](ecom#keyimageinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetItemReleaseCount

**Epic Online Services Function:** [EOS_Ecom_GetItemReleaseCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-item-release-count)

This function returns the number of releases that are associated with a given cached item for a local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetItemReleaseCount(user, ItemId)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item release is being accessed|
|ItemId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the releases for|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_CopyItemReleaseByIndex

**Epic Online Services Function:** [EOS_Ecom_CopyItemReleaseByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-item-release-by-index)

This function fetches a release from a given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_CopyItemReleaseByIndex(user, ItemId, ReleaseIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item release is being copied|
|ItemId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the releases for|
|ReleaseIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the release to get|

<br>

 <br>

<br>

**Returns:**

> [CatalogRelease](ecom#catalogrelease)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_GetTransactionCount

**Epic Online Services Function:** [EOS_Ecom_GetTransactionCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-transaction-count)

This function returns the number of transactions that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_GetTransactionCount(user)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose transaction count to get|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_Transaction_GetTransactionIdByIndexTransaction

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetTransactionId](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-transaction-get-transaction-id)

This function gets the ID of the transaction with the given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_Transaction_GetTransactionIdByIndexTransaction(user, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the transaction to get|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_Transaction_GetEntitlementsCountByIndexTransaction

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetEntitlementsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-entitlements-count)

This function returns the number of entitlements that are part of this transaction.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_Transaction_GetEntitlementsCountByIndexTransaction(user, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the transaction to get|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_Transaction_GetEntitlementsCountByIdTransaction

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetEntitlementsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-entitlements-count)

This function returns the number of entitlements that are part of this transaction.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_Transaction_GetEntitlementsCountByIdTransaction(user, TransactionId)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|TransactionId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the transaction to get|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIndexTransaction

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-index)

This function fetches an entitlement from a given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIndexTransaction(user, TransactionIndex, EntitlementIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|TransactionIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the transaction to get|
|EntitlementIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the entitlement to get|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIdTransaction

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-id)

This function fetches an entitlement from a given index.

<br>

**Syntax:**

> ```gml
> EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIdTransaction(user, TransactionId, EntitlementIndex)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|TransactionId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the transaction to get|
|EntitlementIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the entitlement to get|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# Entitlement

**Epic Online Services Struct:** [EOS_Ecom_Entitlement](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-entitlement)

This struct contains information about a single entitlement associated with an account.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EpicGames_Success`).

This struct is referenced by the following functions:

* [EpicGames_Ecom_CopyEntitlementByIndex](ecom#epicgames_ecom_copyentitlementbyindex)
* [EpicGames_Ecom_CopyEntitlementByNameAndIndex](ecom#epicgames_ecom_copyentitlementbynameandindex)
* [EpicGames_Ecom_CopyEntitlementById](ecom#epicgames_ecom_copyentitlementbyid)
* [EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIndexTransaction](ecom#epicgames_ecom_transaction_copyentitlementbyindexbyindextransaction)
* [EpicGames_Ecom_Transaction_CopyEntitlementByIndexByIdTransaction](ecom#epicgames_ecom_transaction_copyentitlementbyindexbyidtransaction)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|Redeemed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true` then the catalog has this entitlement marked as redeemed|
|CatalogItemId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the item associated with the offer which granted this entitlement|
|EndTimestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not -1 then this is a POSIX timestamp that this entitlement will end|
|EntitlementId|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the entitlement owned by an account|
|EntitlementName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the entitlement|
|ServerIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If queried using pagination then `ServerIndex` represents the index of the entitlement as it exists on the server. If not queried using pagination then `ServerIndex` will be -1.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# CatalogOffer

**Epic Online Services Struct:** [EOS_Ecom_CatalogOffer](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-catalog-offer)

This struct contains information about a single offer within the catalog.

Prices are stored in the lowest denomination for the associated currency. If CurrencyCode is "USD" then a price of 299 represents "$2.99".

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EpicGames_Success`).

This struct is referenced by the following functions:

* [EpicGames_Ecom_CopyOfferByIndex](ecom#epicgames_ecom_copyofferbyindex)
* [EpicGames_Ecom_CopyOfferById](ecom#epicgames_ecom_copyofferbyid)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EpicGames_Result](general#epicgames_result)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|bAvailableForPurchase|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|True if the user can purchase this offer.|
|CatalogNamespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product namespace in which this offer exists|
|CurrencyCode|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Currency Code for this offer|
|CurrentPrice64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current price including discounts of this offer as a 64-bit number.|
|DecimalPoint|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The decimal point for the provided price. For example, DecimalPoint '2' and CurrentPrice64 '12345' would be '123.45'.|
|DescriptionText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 description of this offer|
|DiscountPercentage|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A value from 0 to 100 define the percentage of the OrignalPrice that the CurrentPrice represents|
|EffectiveDateTimestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Timestamp indicating the effective date of the offer. Can be ignored if set to -1.|
|Id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of this offer|
|LongDescriptionText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 long description of this offer|
|OriginalPrice64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The original price of this offer as a 64-bit number|
|PriceResult|[EpicGames_Result](general#epicgames_result)|If this value is `EpicGames_Success` then `OriginalPrice64`, `CurrentPrice64`, and `DiscountPercentage` contain valid data. Otherwise, this value represents the error that occurred on the price query.|
|PurchaseLimit|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of times that the offer can be purchased. A negative value implies there is no limit.|
|ReleaseDateTimestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Timestamp indicating when the time when the offer was released. Can be ignored if set to -1.|
|ServerIndex|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of this offer as it exists on the server. This is useful for understanding pagination data.|
|TitleText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 title of this offer|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# CatalogItem

**Epic Online Services Struct:** [EOS_Ecom_CatalogItem](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-catalog-item)

This struct contains information about a single item within the catalog.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EpicGames_Success`).

This struct is referenced by the following functions:

* [EpicGames_Ecom_CopyOfferItemByIndex](ecom#epicgames_ecom_copyofferitembyindex)
* [EpicGames_Ecom_CopyItemById](ecom#epicgames_ecom_copyitembyid)

<br>

|Member|Type|Description|
|----|----|----|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|bAvailableForPurchase|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|CatalogNamespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product namespace in which this item exists|
|DescriptionText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 description of this item|
|DeveloperText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 developer of this item|
|EntitlementEndTimestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not -1 then this is the POSIX timestamp that the entitlement will end|
|EntitlementName|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement name associated with this item|
|Id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of this item|
|ItemType|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of item as defined in the catalog|
|LongDescriptionText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 long description of this item|
|TechnicalDetailsText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 technical details of this item|
|TitleText|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 title of this item|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# KeyImageInfo

**Epic Online Services Struct:** [EOS_Ecom_KeyImageInfo](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-key-image-info)

This struct contains information about a key image used by the catalog.

A Key Image is defined within Dev Portal and is associated with a Catalog Item. It is intended to be used to provide imagery for an in-game store.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EpicGames_Success`).

This struct is referenced by the following functions:

* [EpicGames_Ecom_CopyOfferImageInfoByIndex](ecom#epicgames_ecom_copyofferimageinfobyindex)
* [EpicGames_Ecom_CopyItemImageInfoByIndex](ecom#epicgames_ecom_copyitemimageinfobyindex)

<br>

|Member|Type|Description|
|----|----|----|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|Height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The expected height in pixels of the image|
|Width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The expected width in pixels of the image|
|Type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Describes the usage of the image (ex home_thumbnail)|
|Url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL of the image|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# CatalogRelease

**Epic Online Services Function:** [EOS_Ecom_CatalogRelease](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-catalog-release)

This struct contains information about a single release within the catalog.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EpicGames_Success`).

This struct is referenced by the following functions:

* [EpicGames_Ecom_CopyItemReleaseByIndex](ecom#epicgames_ecom_copyitemreleasebyindex)

<br>

|Member|Type|Description|
|----|----|----|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code for the operation. `EpicGames_Success` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|CompatibleAppIds|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of compatible App IDs|
|CompatiblePlatforms|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of compatible platforms|
|ReleaseNote|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Release note for compatible versions|

<br>