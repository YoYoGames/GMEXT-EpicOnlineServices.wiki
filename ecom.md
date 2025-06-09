<a id="top"></a>

# **Ecom**

**Epic Online Services Interface:** [Ecom](https://dev.epicgames.com/docs/api-ref/interfaces/ecom)

The Ecom module gives developers using Epic Online Services the ability to interact with the Epic Games Store. With this interface, you can manage products ranging from full games and downloadable content (DLC) to virtual goods and in-game currency. This includes making offers, completing purchase transactions, verifying ownership, and redeeming purchased items.

## Functions

These are the functions of the Ecom module:

* [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership)
* [eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids)
* [eos_ecom_query_ownership_token](ecom#eos_ecom_query_ownership_token)
* [eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements)
* [eos_ecom_query_entitlement_token](ecom#eos_ecom_query_entitlement_token)
* [eos_ecom_query_offers](ecom#eos_ecom_query_offers)
* [eos_ecom_checkout](ecom#eos_ecom_checkout)
* [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements)
* [eos_ecom_get_last_redeemed_entitlements_count](ecom#eos_ecom_get_last_redeemed_entitlements_count)
* [eos_ecom_copy_last_redeemed_entitlement_by_index](ecom#eos_ecom_copy_last_redeemed_entitlement_by_index)
* [eos_ecom_get_entitlements_count](ecom#eos_ecom_get_entitlements_count)
* [eos_ecom_get_entitlements_by_name_count](ecom#eos_ecom_get_entitlements_by_name_count)
* [eos_ecom_copy_entitlement_by_index](ecom#eos_ecom_copy_entitlement_by_index)
* [eos_ecom_copy_entitlement_by_name_and_index](ecom#eos_ecom_copy_entitlement_by_name_and_index)
* [eos_ecom_copy_entitlement_by_id](ecom#eos_ecom_copy_entitlement_by_id)
* [eos_ecom_get_offer_count](ecom#eos_ecom_get_offer_count)
* [eos_ecom_copy_offer_by_index](ecom#eos_ecom_copy_offer_by_index)
* [eos_ecom_copy_offer_by_id](ecom#eos_ecom_copy_offer_by_id)
* [eos_ecom_get_offer_item_count](ecom#eos_ecom_get_offer_item_count)
* [eos_ecom_copy_offer_item_by_index](ecom#eos_ecom_copy_offer_item_by_index)
* [eos_ecom_copy_item_by_id](ecom#eos_ecom_copy_item_by_id)
* [eos_ecom_get_offer_image_info_count](ecom#eos_ecom_get_offer_image_info_count)
* [eos_ecom_copy_offer_image_info_by_index](ecom#eos_ecom_copy_offer_image_info_by_index)
* [eos_ecom_get_item_image_info_count](ecom#eos_ecom_get_item_image_info_count)
* [eos_ecom_copy_item_image_info_by_index](ecom#eos_ecom_copy_item_image_info_by_index)
* [eos_ecom_get_item_release_count](ecom#eos_ecom_get_item_release_count)
* [eos_ecom_copy_item_release_by_index](ecom#eos_ecom_copy_item_release_by_index)
* [eos_ecom_get_transaction_count](ecom#eos_ecom_get_transaction_count)
* [eos_ecom_transaction_get_transaction_id_by_index_transaction](ecom#eos_ecom_transaction_get_transaction_id_by_index_transaction)
* [eos_ecom_transaction_get_entitlements_count_by_index_transaction](ecom#eos_ecom_transaction_get_entitlements_count_by_index_transaction)
* [eos_ecom_transaction_get_entitlements_count_by_id_transaction](ecom#eos_ecom_transaction_get_entitlements_count_by_id_transaction)
* [eos_ecom_transaction_copy_entitlement_by_index_by_index_transaction](ecom#eos_ecom_transaction_copy_entitlement_by_index_by_index_transaction)
* [eos_ecom_transaction_copy_entitlement_by_index_by_id_transaction](ecom#eos_ecom_transaction_copy_entitlement_by_index_by_id_transaction)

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

# eos_ecom_query_ownership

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
> eos_ecom_query_ownership(user, catalog_item_ids, catalog_namespace)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership to query|
|catalog_item_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of Catalog Item IDs to check for ownership|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Optional product namespace, if not the one specified during initialisation|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_ecom_query_ownership"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership was queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_ownership_by_sandbox_ids

**Epic Online Services Function:** [EOS_Ecom_QueryOwnershipBySandboxIds](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-ownership-by-sandbox-ids)

This function queries the ownership status of all catalog item IDs under the given list of Sandbox IDs defined with Epic Online Services.
This data will be cached for a limited time and retrieved again from the backend when necessary.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_ownership_by_sandbox_ids(user, sandbox_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership to query|
|sandbox_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of sandbox IDs to check for ownership|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string `"eos_ecom_query_ownership_by_sandbox_ids"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership was queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_ownership_token

**Epic Online Services Function:** [EOS_Ecom_QueryOwnershipToken](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-ownership-token)

This function queries the ownership status for a given list of catalog item IDs defined with Epic Online Services.
The data is returned via the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) in the form of a signed JWT that should be verified by an external backend server using a public key for authenticity.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_ownership_token(user, catalog_item_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership token you want to query|
|catalog_item_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of Catalog Item IDs to check for ownership, matching in number to the CatalogItemIdCount|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_ecom_query_ownership_token"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership token was queried|
|ownership_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Ownership token containing details about the catalog items queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_entitlements

**Epic Online Services Function:** [EOS_Ecom_QueryEntitlements](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-entitlements)

This function queries the entitlement information defined with Epic Online Services.

A set of entitlement names can be provided to filter the set of entitlements associated with the account.
This data will be cached for a limited time and retrieved again from the backend when necessary.
Depending on the number of entitlements passed, the SDK splits the query into smaller batch requests to the backend and aggregates the result.

> [!NOTE]
>
>  If one of the request batches fails, no data is cached and the entire query is marked as failed.

Use [eos_ecom_copy_entitlement_by_index](ecom#eos_ecom_copy_entitlement_by_index), [eos_ecom_copy_entitlement_by_name_and_index](ecom#eos_ecom_copy_entitlement_by_name_and_index), and [eos_ecom_copy_entitlement_by_id](ecom#eos_ecom_copy_entitlement_by_id) to get the entitlement details.
Use [eos_ecom_get_entitlements_by_name_count](ecom#eos_ecom_get_entitlements_by_name_count) to retrieve the number of entitlements with a specific entitlement name.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_entitlements(user, entitlement_names, include_redeemed)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlements you want to retrieve|
|entitlement_names|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|An array of entitlement names that you want to check|
|include_redeemed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true`, entitlements that have been redeemed will be included in the results|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_ecom_query_entitlements`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement was queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_entitlement_token

**Epic Online Services Function:** [EOS_Ecom_QueryEntitlementToken](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-entitlement-token)

This function queries the entitlement verification status defined with Epic Online Services.

An optional set of entitlement names can be provided to filter the set of entitlements associated with the account.
The data is returned via the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) in the form of a signed JWT that should be verified by an external backend server using a public key for authenticity.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_entitlement_token(user, entitlement_names)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose Entitlements you want to retrieve|
|entitlement_names|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|An array of Entitlement Names that you want to check|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_ecom_query_entitlement_token"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement was queried|
|entitlement_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Entitlements token containing details about the catalog items queried|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_offers

**Epic Online Services Function:** [EOS_Ecom_QueryOffers](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-query-offers)

This function queries for a list of catalog offers defined with Epic Online Services.
This data will be cached for a limited time and retrieved again from the backend when necessary.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_offers(user, override_catalog_namespace)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer to query|
|override_catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If not provided then the SandboxId is used as the catalog namespace|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_ecom_query_offers"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer was queried; needed for localisation of Catalog Item (Item) description text and pricing information|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_checkout

**Epic Online Services Function:** [EOS_Ecom_Checkout](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-checkout)

This function initiates the purchase flow for a set of offers. The [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) is triggered after the purchase flow.

On success, the set of entitlements that were unlocked will be cached.
On success, a Transaction ID will be returned. The Transaction ID can be used with the `eos_ecom_transaction_*` functions to retrieve the entitlements rewarded by the purchase.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_checkout(user, entries, override_catalog_namespace)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is making the purchase|
|entries|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of strings, each containing the details of a single offer|
|override_catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog namespace will be the current Sandbox ID, unless overridden by this field|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_ecom_checkout"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|A text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who initiated the purchase|
|transaction_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The transaction ID|
|offer_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of offer IDs|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_redeem_entitlements

**Epic Online Services Function:** [EOS_Ecom_RedeemEntitlements](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-redeem-entitlements)

This function requests that the provided entitlement be marked redeemed. This will cause that entitlement to no longer be returned from [eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements) unless the `bIncludeRedeemed` request flag is set to `true`.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Social Async Event](https://manual.gamemaker.io/monthly/en/The_Asset_Editors/Object_Properties/Async_Events/Social.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_redeem_entitlements(user, entitlement_ids)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who is redeeming Entitlements|
|entitlement_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm)|The array of entitlements to redeem|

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
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"eos_ecom_redeem_entitlements"`|
|identifier|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The asynchronous listener ID|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|account_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the user who has redeemed entitlements|
|redeemed_entitlement_ids_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of redeemed entitlements|

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_last_redeemed_entitlements_count

**Epic Online Services Function:** [EOS_Ecom_GetLastRedeemedEntitlementsCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-last-redeemed-entitlements-count)

This function returns the number of entitlements that were redeemed during the last [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements) call.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_last_redeemed_entitlements_count(user)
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

# eos_ecom_copy_last_redeemed_entitlement_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyLastRedeemedEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-last-redeemed-entitlement-by-index)

This function fetches a redeemed entitlement ID from a given index.
Only entitlements that were redeemed during the last [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements) call can be copied.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_last_redeemed_entitlement_by_index(user, redeemed_entitlement_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose last redeemed entitlement ID is being copied|
|redeemed_entitlement_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the last redeemed entitlement ID to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_entitlements_count

**Epic Online Services Function:** [EOS_Ecom_GetEntitlementsCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-entitlements-count)

This function returns the number of entitlements that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_entitlements_count(user)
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

# eos_ecom_get_entitlements_by_name_count

**Epic Online Services Function:** [EOS_Ecom_GetEntitlementsByNameCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-entitlements-by-name-count)

This function returns the number of entitlements with the given entitlement name that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_entitlements_by_name_count(user, entitlement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user for which to retrieve the entitlement count|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the entitlement to count in the cache|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_entitlement_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-index)

This function fetches an entitlement from a given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_entitlement_by_index(user, index)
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

# eos_ecom_copy_entitlement_by_name_and_index

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-name-and-index)

This function fetches a single entitlement with a given Entitlement Name. The index is used to access individual entitlements among those with the same Entitlement Name. The Index can be a value from 0 to one less than the result from [eos_ecom_get_entitlements_by_name_count](ecom#eos_ecom_get_entitlements_by_name_count).

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_entitlement_by_name_and_index(user, entitlement_name, index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement is being copied|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the entitlement to retrieve from the cache|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of the entitlement within the named set to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_entitlement_by_id

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-id)

This function fetches the entitlement with the given ID.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_entitlement_by_id(user, entitlement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement is being copied|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the entitlement to retrieve from the cache|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_offer_count

**Epic Online Services Function:** [EOS_Ecom_GetOfferCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-offer-count)

This function returns the number of offers that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_offer_count(user)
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

# eos_ecom_copy_offer_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyOfferByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-by-index)

This function fetches an offer from a given index. The pricing and text are localised to the provided account.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_by_index(user, offer_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer is being copied|
|offer_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the offer to get.|

<br>

 <br>

<br>

**Returns:**

> [CatalogOffer](ecom#catalogoffer)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_offer_by_id

**Epic Online Services Function:** [EOS_Ecom_CopyOfferById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-by-id)

This function fetches an offer with a given ID. The pricing and text are localised to the provided account.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_by_id(user, offer_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer is being copied|
|offer_index|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get.|

<br>

 <br>

<br>

**Returns:**

> [CatalogOffer](ecom#catalogoffer)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_offer_item_count

**Epic Online Services Function:** [EOS_Ecom_GetOfferItemCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-offer-item-count)

This function fetches the number of items that are associated with a given cached offer for a local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_offer_item_count(user, offer_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who made the initial request for the Catalog Offer through [eos_ecom_query_offers](ecom#eos_ecom_query_offers)|
|offer_index|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An ID that corresponds to a cached Catalog Offer (retrieved by [eos_ecom_copy_offer_by_index](ecom#eos_ecom_copy_offer_by_index))|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_offer_item_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyOfferItemByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-item-by-index)

This function fetches an item from a given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_item_by_index(user, offer_id, item_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item is being copied|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get the items for.|
|item_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the item to get|

<br>

 <br>

<br>

**Returns:**

> [CatalogItem](ecom#catalogitem)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_item_by_id

**Epic Online Services Function:** [EOS_Ecom_CopyItemById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-item-by-id)

This function fetches an item with a given ID.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_item_by_id(user, item_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item is being copied|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get|

<br>

 <br>

<br>

**Returns:**

> [CatalogItem](ecom#catalogitem)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_offer_image_info_count

**Epic Online Services Function:** [EOS_Ecom_GetOfferImageInfoCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-offer-image-info-count)

This function returns the number of images that are associated with a given cached offer for a local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_offer_image_info_count(user, offer_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer image is being accessed.|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get the images for.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_offer_image_info_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyOfferByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-offer-image-info-by-index)

This function fetches an image from a given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_image_info_by_index(user, offer_id, image_info_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offer image is being copied.|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the offer to get the images for.|
|image_info_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the image to get.|

<br>

 <br>

<br>

**Returns:**

> [KeyImageInfo](ecom#keyimageinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_item_image_info_count

**Epic Online Services Function:** [EOS_Ecom_GetItemImageInfoCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-item-image-info-count)

This function returns the number of images that are associated with a given cached item for a local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_item_image_info_count(user, item_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item image is being accessed|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the images for.|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_item_image_info_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyItemImageInfoByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-item-image-info-by-index)

This function fetches an image from a given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_item_image_info_by_index(user, item_id, image_info_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item image is being copied|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the images for|
|image_info_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the image to get|

<br>

 <br>

<br>

**Returns:**

> [KeyImageInfo](ecom#keyimageinfo)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_item_release_count

**Epic Online Services Function:** [EOS_Ecom_GetItemReleaseCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-item-release-count)

This function returns the number of releases that are associated with a given cached item for a local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_item_release_count(user, item_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item release is being accessed|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the releases for|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_item_release_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyItemReleaseByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-item-release-by-index)

This function fetches a release from a given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_item_release_by_index(user, item_id, release_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose item release is being copied|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the item to get the releases for|
|release_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the release to get|

<br>

 <br>

<br>

**Returns:**

> [CatalogRelease](ecom#catalogrelease)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_transaction_count

**Epic Online Services Function:** [EOS_Ecom_GetTransactionCount](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-get-transaction-count)

This function returns the number of transactions that are cached for a given local user.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_transaction_count(user)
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

# eos_ecom_transaction_get_transaction_id_by_index_transaction

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetTransactionId](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-transaction-get-transaction-id)

This function gets the ID of the transaction with the given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_get_transaction_id_by_index_transaction(user, index)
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

# eos_ecom_transaction_get_entitlements_count_by_index_transaction

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetEntitlementsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-entitlements-count)

This function returns the number of entitlements that are part of this transaction.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_get_entitlements_count_by_index_transaction(user, index)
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

# eos_ecom_transaction_get_entitlements_count_by_id_transaction

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetEntitlementsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-entitlements-count)

This function returns the number of entitlements that are part of this transaction.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_get_entitlements_count_by_id_transaction(user, transaction_id)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|transaction_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the transaction to get|

<br>

 <br>

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_transaction_copy_entitlement_by_index_by_index_transaction

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByIndex](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-index)

This function fetches an entitlement from a given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_copy_entitlement_by_index_by_index_transaction(user, transaction_index, entitlement_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|transaction_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the transaction to get|
|entitlement_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the entitlement to get|

<br>

 <br>

<br>

**Returns:**

> [Entitlement](ecom#entitlement)

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_transaction_copy_entitlement_by_index_by_id_transaction

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementById](https://dev.epicgames.com/docs/en-US/api-ref/functions/eos-ecom-copy-entitlement-by-id)

This function fetches an entitlement from a given index.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_copy_entitlement_by_index_by_id_transaction(user, transaction_id, entitlement_index)
> ```

|Argument|Type|Description|
|----|----|----|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user who is associated with the transaction|
|transaction_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ID of the transaction to get|
|entitlement_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of the entitlement to get|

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
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EOS_RESULT.SUCCESS`).

This struct is referenced by the following functions:

* [eos_ecom_copy_entitlement_by_index](ecom#eos_ecom_copy_entitlement_by_index)
* [eos_ecom_copy_entitlement_by_name_and_index](ecom#eos_ecom_copy_entitlement_by_name_and_index)
* [eos_ecom_copy_entitlement_by_id](ecom#eos_ecom_copy_entitlement_by_id)
* [eos_ecom_transaction_copy_entitlement_by_index_by_index_transaction](ecom#eos_ecom_transaction_copy_entitlement_by_index_by_index_transaction)
* [eos_ecom_transaction_copy_entitlement_by_index_by_id_transaction](ecom#eos_ecom_transaction_copy_entitlement_by_index_by_id_transaction)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|redeemed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If `true` then the catalog has this entitlement marked as redeemed|
|catalog_item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the item associated with the offer which granted this entitlement|
|end_timestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not -1 then this is a POSIX timestamp that this entitlement will end|
|entitlement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|ID of the entitlement owned by an account|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Name of the entitlement|
|server_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If queried using pagination then `server_index` represents the index of the entitlement as it exists on the server. If not queried using pagination then `server_index` will be -1.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# CatalogOffer

**Epic Online Services Struct:** [EOS_Ecom_CatalogOffer](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-catalog-offer)

This struct contains information about a single offer within the catalog.

Prices are stored in the lowest denomination for the associated currency. If `currency_code` is `"USD"` then a price of 299 represents `"$2.99"`.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EOS_RESULT.SUCCESS`).

This struct is referenced by the following functions:

* [eos_ecom_copy_offer_by_index](ecom#eos_ecom_copy_offer_by_index)
* [eos_ecom_copy_offer_by_id](ecom#eos_ecom_copy_offer_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|status|[EOS_RESULT](general#eos_result)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|available_for_purchase|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|True if the user can purchase this offer.|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product namespace in which this offer exists|
|currency_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Currency Code for this offer|
|current_price64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current price including discounts of this offer as a 64-bit number.|
|decimal_point|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The decimal point for the provided price. For example, `decimal_point` '2' and `current_price64` '12345' would be '123.45'.|
|description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 description of this offer|
|discount_percentage|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A value from 0 to 100 define the percentage of the original price that the current price represents|
|effective_date_timestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Timestamp indicating the effective date of the offer. Can be ignored if set to -1.|
|offer_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of this offer|
|long_description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 long description of this offer|
|original_price64|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The original price of this offer as a 64-bit number|
|price_result|[EOS_RESULT](general#eos_result)|If this value is `EOS_RESULT.SUCCESS` then `original_price64`, `current_price64`, and `discount_percentage` contain valid data. Otherwise, this value represents the error that occurred on the price query.|
|purchase_limit|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of times that the offer can be purchased. A negative value implies there is no limit.|
|release_date_timestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Timestamp indicating when the time when the offer was released. Can be ignored if set to -1.|
|server_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The index of this offer as it exists on the server. This is useful for understanding pagination data.|
|title_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 title of this offer|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# CatalogItem

**Epic Online Services Struct:** [EOS_Ecom_CatalogItem](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-catalog-item)

This struct contains information about a single item within the catalog.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EOS_RESULT.SUCCESS`).

This struct is referenced by the following functions:

* [eos_ecom_copy_offer_item_by_index](ecom#eos_ecom_copy_offer_item_by_index)
* [eos_ecom_copy_item_by_id](ecom#eos_ecom_copy_item_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|available_for_purchase|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)||
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Product namespace in which this item exists|
|description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 description of this item|
|developer_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 developer of this item|
|entitlement_end_timestamp|[Int64](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If not -1 then this is the POSIX timestamp that the entitlement will end|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement name associated with this item|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of this item|
|item_type|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The type of item as defined in the catalog|
|long_description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 long description of this item|
|technical_details_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 technical details of this item|
|title_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localised UTF-8 title of this item|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# KeyImageInfo

**Epic Online Services Struct:** [EOS_Ecom_KeyImageInfo](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-key-image-info)

This struct contains information about a key image used by the catalog.

A Key Image is defined within Dev Portal and is associated with a Catalog Item. It is intended to be used to provide imagery for an in-game store.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EOS_RESULT.SUCCESS`).

This struct is referenced by the following functions:

* [eos_ecom_copy_offer_image_info_by_index](ecom#eos_ecom_copy_offer_image_info_by_index)
* [eos_ecom_copy_item_image_info_by_index](ecom#eos_ecom_copy_item_image_info_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The expected height in pixels of the image|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The expected width in pixels of the image|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Describes the usage of the image (e.g. home_thumbnail)|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL of the image|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# CatalogRelease

**Epic Online Services Function:** [EOS_Ecom_CatalogRelease](https://dev.epicgames.com/docs/api-ref/structs/eos-ecom-catalog-release)

This struct contains information about a single release within the catalog.

> [!NOTE]
>
>  `status` and `status_message` will always be present in the struct, all other variables are only present on success (i.e. when `status` equals `EOS_RESULT.SUCCESS`).

This struct is referenced by the following functions:

* [eos_ecom_copy_item_release_by_index](ecom#eos_ecom_copy_item_release_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|status|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The status code for the operation. `EOS_RESULT.SUCCESS` indicates that the operation succeeded; other codes indicate errors|
|status_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Text representation of the status code|
|compatible_app_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of compatible App IDs|
|compatible_platforms|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of compatible platforms|
|release_note|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Release note for compatible versions|

<br>