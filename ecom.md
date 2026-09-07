<a id="top"></a>

# **Ecom**

**Epic Online Services Interface:** [Ecom Interface](https://dev.epicgames.com/docs/game-services/eos-ecom-interface)

The Ecom (E-Commerce) Interface lets you query and sell your game's catalog items, manage entitlements,
and check ownership - covering the full loop from browsing offers to completing a purchase through the
Epic Overlay.

## Functions

Provided functions:

* [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership)
* [eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids)
* [eos_ecom_query_ownership_token](ecom#eos_ecom_query_ownership_token)
* [eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements)
* [eos_ecom_query_entitlement_token](ecom#eos_ecom_query_entitlement_token)
* [eos_ecom_query_offers](ecom#eos_ecom_query_offers)
* [eos_ecom_checkout](ecom#eos_ecom_checkout)
* [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements)
* [eos_ecom_get_item_ownership_count](ecom#eos_ecom_get_item_ownership_count)
* [eos_ecom_copy_item_ownership_at_index](ecom#eos_ecom_copy_item_ownership_at_index)
* [eos_ecom_get_sandbox_ownership_count](ecom#eos_ecom_get_sandbox_ownership_count)
* [eos_ecom_copy_sandbox_ownership_at_index](ecom#eos_ecom_copy_sandbox_ownership_at_index)
* [eos_ecom_get_entitlements_count](ecom#eos_ecom_get_entitlements_count)
* [eos_ecom_get_entitlements_by_name_count](ecom#eos_ecom_get_entitlements_by_name_count)
* [eos_ecom_copy_entitlement_by_index](ecom#eos_ecom_copy_entitlement_by_index)
* [eos_ecom_copy_entitlement_by_name_and_index](ecom#eos_ecom_copy_entitlement_by_name_and_index)
* [eos_ecom_copy_entitlement_by_id](ecom#eos_ecom_copy_entitlement_by_id)
* [eos_ecom_get_last_redeemed_entitlements_count](ecom#eos_ecom_get_last_redeemed_entitlements_count)
* [eos_ecom_copy_last_redeemed_entitlement_by_index](ecom#eos_ecom_copy_last_redeemed_entitlement_by_index)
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
* [eos_ecom_copy_transaction_by_index](ecom#eos_ecom_copy_transaction_by_index)
* [eos_ecom_copy_transaction_by_id](ecom#eos_ecom_copy_transaction_by_id)
* [eos_ecom_transaction_get_transaction_id](ecom#eos_ecom_transaction_get_transaction_id)
* [eos_ecom_transaction_get_entitlements_count](ecom#eos_ecom_transaction_get_entitlements_count)
* [eos_ecom_transaction_copy_entitlement_by_index](ecom#eos_ecom_transaction_copy_entitlement_by_index)
* [eos_ecom_transaction_release](ecom#eos_ecom_transaction_release)

## Structs

These are the structs used by this API:

* [EpicEcomEntitlement](ecom#epicecomentitlement)
* [EpicEcomItemOwnership](ecom#epicecomitemownership)
* [EpicEcomSandboxIdItemOwnership](ecom#epicecomsandboxiditemownership)
* [EpicEcomCatalogOffer](ecom#epicecomcatalogoffer)
* [EpicEcomCatalogItem](ecom#epicecomcatalogitem)
* [EpicEcomKeyImageInfo](ecom#epicecomkeyimageinfo)
* [EpicEcomCatalogRelease](ecom#epicecomcatalogrelease)
* [EpicEcomQueryOwnershipCallbackInfo](ecom#epicecomqueryownershipcallbackinfo)
* [EpicEcomQueryOwnershipBySandboxIdsCallbackInfo](ecom#epicecomqueryownershipbysandboxidscallbackinfo)
* [EpicEcomQueryOwnershipTokenCallbackInfo](ecom#epicecomqueryownershiptokencallbackinfo)
* [EpicEcomQueryEntitlementsCallbackInfo](ecom#epicecomqueryentitlementscallbackinfo)
* [EpicEcomQueryEntitlementTokenCallbackInfo](ecom#epicecomqueryentitlementtokencallbackinfo)
* [EpicEcomQueryOffersCallbackInfo](ecom#epicecomqueryofferscallbackinfo)
* [EpicEcomCheckoutCallbackInfo](ecom#epicecomcheckoutcallbackinfo)
* [EpicEcomRedeemEntitlementsCallbackInfo](ecom#epicecomredeementitlementscallbackinfo)

## Constants

These are the constants used by this API:

* [EpicOwnershipStatus](ecom#epicownershipstatus)
* [EpicEcomItemType](ecom#epicecomitemtype)
* [EpicCheckoutOrientation](ecom#epiccheckoutorientation)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_ownership

**Epic Online Services Function:** [EOS_Ecom_QueryOwnership](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-query-ownership)

Queries the ownership status for a list of catalog item IDs defined with Epic Online Services. The
result is cached locally - read it back with [eos_ecom_get_item_ownership_count](ecom#eos_ecom_get_item_ownership_count) and
[eos_ecom_copy_item_ownership_at_index](ecom#eos_ecom_copy_item_ownership_at_index) once the callback fires with success. A fresh call
to this function replaces the previously cached result for `local_user_id`.

> [!WARNING]
>
>  You should only use this function for startup checks - use Auth or Connect events to more
> reliably determine when to query for ownership changes.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_ownership(local_user_id, catalog_item_ids, catalog_namespace, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership is being queried.|
|catalog_item_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item IDs to query.|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product namespace to use, or an empty string `""` to use the<br>configured default namespace.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomQueryOwnershipCallbackInfo](ecom#epicecomqueryownershipcallbackinfo)||

<br>

**Example:**

```gml
eos_ecom_query_ownership(local_user_id, ["catalog_item_1", "catalog_item_2"], "", function(_result)
{
    if (_result.status == EpicResult.Success)
    {
        var _count = eos_ecom_get_item_ownership_count(local_user_id);
        for (var i = 0; i < _count; i++)
        {
            var _entry = eos_ecom_copy_item_ownership_at_index(local_user_id, i);
            show_debug_message($"{_entry.id}: {_entry.ownership_status}");
        }
    }
});
```
The above code queries ownership for two catalog items and lists the cached result once resolved.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_ownership_by_sandbox_ids

**Epic Online Services Function:** [EOS_Ecom_QueryOwnershipBySandboxIds](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-query-ownership-by-sandbox-ids)

Queries the ownership status of catalog items across a set of sandboxes, for the currently logged in
user. Unlike [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership), this can be queried using an [eos_connect_login](connect#eos_connect_login)
logged in user, and does not require an Epic Account. The result is cached locally - read it back with
[eos_ecom_get_sandbox_ownership_count](ecom#eos_ecom_get_sandbox_ownership_count) and [eos_ecom_copy_sandbox_ownership_at_index](ecom#eos_ecom_copy_sandbox_ownership_at_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_ownership_by_sandbox_ids(local_user_id, sandbox_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user whose ownership is being queried.|
|sandbox_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The sandbox IDs to query ownership within.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomQueryOwnershipBySandboxIdsCallbackInfo](ecom#epicecomqueryownershipbysandboxidscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_ownership_token

**Epic Online Services Function:** [EOS_Ecom_QueryOwnershipToken](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-query-ownership-token)

Retrieves an ownership proof token for a list of catalog item IDs. This token can be verified by an
external service (such as a backend server) to confirm ownership without trusting the client.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_ownership_token(local_user_id, catalog_item_ids, catalog_namespace, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose ownership token is being retrieved.|
|catalog_item_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item IDs to include in the token.|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product namespace to use, or an empty string `""` to use the<br>configured default namespace.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the request completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the request result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomQueryOwnershipTokenCallbackInfo](ecom#epicecomqueryownershiptokencallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_entitlements

**Epic Online Services Function:** [EOS_Ecom_QueryEntitlements](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-query-entitlements)

Queries the backend for the local user's entitlements. Any Epic Games-based entitlements can only be
queried from the running application defined by the Product ID configured with
[Extension Options](extension_options). The result is cached in the SDK's own entitlement cache - read it back with
[eos_ecom_get_entitlements_count](ecom#eos_ecom_get_entitlements_count)/[eos_ecom_get_entitlements_by_name_count](ecom#eos_ecom_get_entitlements_by_name_count) and
the matching `eos_ecom_copy_entitlement_*` accessors.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_entitlements(local_user_id, entitlement_names, include_redeemed, catalog_namespace, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlements are being queried.|
|entitlement_names|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Optional list of entitlement names to query. Pass an empty<br>array to query all entitlements for the product.|
|include_redeemed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether to include already-redeemed entitlements in the result.|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product namespace to use, or an empty string `""` to use the<br>configured default namespace.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomQueryEntitlementsCallbackInfo](ecom#epicecomqueryentitlementscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_entitlement_token

**Epic Online Services Function:** [EOS_Ecom_QueryEntitlementToken](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-query-entitlement-token)

Retrieves an entitlement proof token for a list of entitlement names, which an external service can
verify without trusting the client.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_entitlement_token(local_user_id, entitlement_names, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose entitlement token is being retrieved.|
|entitlement_names|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement names to include in the token.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the request completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the request result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomQueryEntitlementTokenCallbackInfo](ecom#epicecomqueryentitlementtokencallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_query_offers

**Epic Online Services Function:** [EOS_Ecom_QueryOffers](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-query-offers)

Queries the backend catalog for the store offers available to the local user. The result is cached in
the SDK's own offer cache - read it back with [eos_ecom_get_offer_count](ecom#eos_ecom_get_offer_count) and
[eos_ecom_copy_offer_by_index](ecom#eos_ecom_copy_offer_by_index)/[eos_ecom_copy_offer_by_id](ecom#eos_ecom_copy_offer_by_id).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_query_offers(local_user_id, catalog_namespace, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user whose offers are being queried.|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product namespace to use, or an empty string `""` to use the<br>configured default namespace.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the query completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the query result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomQueryOffersCallbackInfo](ecom#epicecomqueryofferscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_checkout

**Epic Online Services Function:** [EOS_Ecom_Checkout](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-checkout)

Starts a checkout for one or more offers. This opens the Epic Overlay's purchase flow; the callback
fires once the player finishes, cancels, or the purchase flow otherwise closes.

> [!NOTE]
>
>  `EpicResult.EcomPurchaseProcessing` can be returned in the callback if the player closed the
> purchase flow overlay after clicking the purchase button - the purchase may still be processing, so
> re-query entitlements shortly afterward rather than treating this as a hard failure.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_checkout(local_user_id, offer_ids, catalog_namespace, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user starting the checkout.|
|offer_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer IDs to purchase.|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product namespace to use, or an empty string `""` to use the<br>configured default namespace.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the checkout flow completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the checkout result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomCheckoutCallbackInfo](ecom#epicecomcheckoutcallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_redeem_entitlements

**Epic Online Services Function:** [EOS_Ecom_RedeemEntitlements](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-redeem-entitlements)

Redeems one or more consumable entitlements, decrementing their available uses. Once redeemed, the
redeemed entitlements can be read back with [eos_ecom_get_last_redeemed_entitlements_count](ecom#eos_ecom_get_last_redeemed_entitlements_count)
and [eos_ecom_copy_last_redeemed_entitlement_by_index](ecom#eos_ecom_copy_last_redeemed_entitlement_by_index).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> eos_ecom_redeem_entitlements(local_user_id, entitlement_ids, callback=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user redeeming entitlements.|
|entitlement_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement IDs to redeem.|
|callback|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|Called once the redemption completes.|

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Fires once with the redemption result.

|Key|Type|Description|
|----|----|----|
|result|[EpicEcomRedeemEntitlementsCallbackInfo](ecom#epicecomredeementitlementscallbackinfo)||

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_item_ownership_count

**Epic Online Services Function:** [EOS_Ecom_GetItemOwnershipCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-item-ownership-count)

Returns the number of item ownership records cached locally for `local_user_id` by the last successful
[eos_ecom_query_ownership](ecom#eos_ecom_query_ownership) call. Returns `0` if no query has completed yet.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_item_ownership_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_item_ownership_at_index

**Epic Online Services Function:** [EOS_Ecom_CopyItemOwnershipByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-item-ownership-by-index)

Fetches an item ownership record from the local ownership cache by index, populated by
[eos_ecom_query_ownership](ecom#eos_ecom_query_ownership).

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_item_ownership_at_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the ownership cache, between 0 and [eos_ecom_get_item_ownership_count](ecom#eos_ecom_get_item_ownership_count) - 1.|

<br>

**Returns:**

> [EpicEcomItemOwnership](ecom#epicecomitemownership)

Returns `undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_sandbox_ownership_count

**Epic Online Services Function:** [EOS_Ecom_GetSandboxOwnershipCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-sandbox-ownership-count)

Returns the number of sandbox ownership records cached locally for `local_user_id` by the last
successful [eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids) call. Returns `0` if no query has
completed yet.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_sandbox_ownership_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_sandbox_ownership_at_index

**Epic Online Services Function:** [EOS_Ecom_CopySandboxOwnershipByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-sandbox-ownership-by-index)

Fetches a sandbox ownership record from the local cache by index, populated by
[eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids).

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_sandbox_ownership_at_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the sandbox ownership cache, between 0 and [eos_ecom_get_sandbox_ownership_count](ecom#eos_ecom_get_sandbox_ownership_count) - 1.|

<br>

**Returns:**

> [EpicEcomSandboxIdItemOwnership](ecom#epicecomsandboxiditemownership)

Returns `undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_entitlements_count

**Epic Online Services Function:** [EOS_Ecom_GetEntitlementsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-entitlements-count)

Returns the total number of entitlements cached for `local_user_id` by the last successful
[eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements) call.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_entitlements_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_entitlements_by_name_count

**Epic Online Services Function:** [EOS_Ecom_GetEntitlementsByNameCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-entitlements-by-name-count)

Returns the number of cached entitlements matching `entitlement_name`. There can be more than one
instance of a given entitlement for players who own multiple copies (e.g. gifted or repurchased).

<br>

**Syntax:**

> ```gml
> eos_ecom_get_entitlements_by_name_count(local_user_id, entitlement_name)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement name to count.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_entitlement_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-entitlement-by-index)

Fetches a cached entitlement by index, populated by [eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements).

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_entitlement_by_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the entitlement cache, between 0 and [eos_ecom_get_entitlements_count](ecom#eos_ecom_get_entitlements_count) - 1.|

<br>

**Returns:**

> [EpicEcomEntitlement](ecom#epicecomentitlement)

Returns `undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_entitlement_by_name_and_index

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementByNameAndIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-entitlement-by-name-and-index)

Fetches a cached entitlement matching `entitlement_name` by index within that name's own count, as
returned by [eos_ecom_get_entitlements_by_name_count](ecom#eos_ecom_get_entitlements_by_name_count).

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_entitlement_by_name_and_index(local_user_id, entitlement_name, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement name to look up.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index within the matching entitlements for `entitlement_name`.|

<br>

**Returns:**

> [EpicEcomEntitlement](ecom#epicecomentitlement)

Returns `undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_entitlement_by_id

**Epic Online Services Function:** [EOS_Ecom_CopyEntitlementById](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-entitlement-by-id)

Fetches a cached entitlement by its unique entitlement ID.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_entitlement_by_id(local_user_id, entitlement_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|entitlement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement ID to look up.|

<br>

**Returns:**

> [EpicEcomEntitlement](ecom#epicecomentitlement)

Returns `undefined` if the entitlement isn't cached.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_last_redeemed_entitlements_count

**Epic Online Services Function:** [EOS_Ecom_GetLastRedeemedEntitlementsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-last-redeemed-entitlements-count)

Returns the number of entitlement IDs redeemed by the last successful
[eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements) call.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_last_redeemed_entitlements_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_last_redeemed_entitlement_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyLastRedeemedEntitlementByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-last-redeemed-entitlement-by-index)

Fetches an entitlement ID redeemed by the last successful [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements) call.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_last_redeemed_entitlement_by_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the redeemed entitlements list, between 0 and [eos_ecom_get_last_redeemed_entitlements_count](ecom#eos_ecom_get_last_redeemed_entitlements_count) - 1.|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

Returns an empty string `""` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_offer_count

**Epic Online Services Function:** [EOS_Ecom_GetOfferCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-offer-count)

Returns the number of offers cached for `local_user_id` by the last successful
[eos_ecom_query_offers](ecom#eos_ecom_query_offers) call.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_offer_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_offer_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyOfferByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-offer-by-index)

Fetches a cached catalog offer by index, populated by [eos_ecom_query_offers](ecom#eos_ecom_query_offers).

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_by_index(local_user_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the offer cache, between 0 and [eos_ecom_get_offer_count](ecom#eos_ecom_get_offer_count) - 1.|

<br>

**Returns:**

> [EpicEcomCatalogOffer](ecom#epicecomcatalogoffer)

Returns `undefined` if `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_offer_by_id

**Epic Online Services Function:** [EOS_Ecom_CopyOfferById](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-offer-by-id)

Fetches a cached catalog offer by its offer ID.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_by_id(local_user_id, offer_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer ID to look up.|

<br>

**Returns:**

> [EpicEcomCatalogOffer](ecom#epicecomcatalogoffer)

Returns `undefined` if the offer isn't cached.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_offer_item_count

**Epic Online Services Function:** [EOS_Ecom_GetOfferItemCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-offer-item-count)

Returns the number of catalog items included in the given offer.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_offer_item_count(local_user_id, offer_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer ID to inspect.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_offer_item_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyOfferItemByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-offer-item-by-index)

Fetches a catalog item included in `offer_id` by index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_item_by_index(local_user_id, offer_id, item_index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer ID to look up items from.|
|item_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the offer's item list, between 0 and [eos_ecom_get_offer_item_count](ecom#eos_ecom_get_offer_item_count) - 1.|

<br>

**Returns:**

> [EpicEcomCatalogItem](ecom#epicecomcatalogitem)

Returns `undefined` if `item_index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_item_by_id

**Epic Online Services Function:** [EOS_Ecom_CopyItemById](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-item-by-id)

Fetches a cached catalog item by its item ID.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_item_by_id(local_user_id, item_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item ID to look up.|

<br>

**Returns:**

> [EpicEcomCatalogItem](ecom#epicecomcatalogitem)

Returns `undefined` if the item isn't cached.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_offer_image_info_count

**Epic Online Services Function:** [EOS_Ecom_GetOfferImageInfoCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-offer-image-info-count)

Returns the number of key images available for the given offer.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_offer_image_info_count(local_user_id, offer_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer ID to inspect.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_offer_image_info_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyOfferImageInfoByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-offer-image-info-by-index)

Fetches a key image for the given offer by index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_offer_image_info_by_index(local_user_id, offer_id, image_info_index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|offer_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer ID to look up images from.|
|image_info_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the offer's image list, between 0 and [eos_ecom_get_offer_image_info_count](ecom#eos_ecom_get_offer_image_info_count) - 1.|

<br>

**Returns:**

> [EpicEcomKeyImageInfo](ecom#epicecomkeyimageinfo)

Returns `undefined` if `image_info_index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_item_image_info_count

**Epic Online Services Function:** [EOS_Ecom_GetItemImageInfoCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-item-image-info-count)

Returns the number of key images available for the given catalog item.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_item_image_info_count(local_user_id, item_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item ID to inspect.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_item_image_info_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyItemImageInfoByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-item-image-info-by-index)

Fetches a key image for the given catalog item by index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_item_image_info_by_index(local_user_id, item_id, image_info_index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item ID to look up images from.|
|image_info_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the item's image list, between 0 and [eos_ecom_get_item_image_info_count](ecom#eos_ecom_get_item_image_info_count) - 1.|

<br>

**Returns:**

> [EpicEcomKeyImageInfo](ecom#epicecomkeyimageinfo)

Returns `undefined` if `image_info_index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_item_release_count

**Epic Online Services Function:** [EOS_Ecom_GetItemReleaseCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-item-release-count)

Returns the number of release records available for the given catalog item.

<br>

**Syntax:**

> ```gml
> eos_ecom_get_item_release_count(local_user_id, item_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item ID to inspect.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_item_release_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyItemReleaseByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-item-release-by-index)

Fetches a release record for the given catalog item by index.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_item_release_by_index(local_user_id, item_id, release_index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item ID to look up releases from.|
|release_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the item's release list, between 0 and [eos_ecom_get_item_release_count](ecom#eos_ecom_get_item_release_count) - 1.|

<br>

**Returns:**

> [EpicEcomCatalogRelease](ecom#epicecomcatalogrelease)

Returns `undefined` if `release_index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_get_transaction_count

**Epic Online Services Function:** [EOS_Ecom_GetTransactionCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-get-transaction-count)

Returns the number of successful transactions the SDK is currently caching for `local_user_id`
(accumulates across every checkout since the platform was created).

<br>

**Syntax:**

> ```gml
> eos_ecom_get_transaction_count(local_user_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_transaction_by_index

**Epic Online Services Function:** [EOS_Ecom_CopyTransactionByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-transaction-by-index)

Retrieves a transaction handle by index. The handle is registered locally the first time it's copied
- release it with [eos_ecom_transaction_release](ecom#eos_ecom_transaction_release) once you're done with it.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_transaction_by_index(local_user_id, transaction_index)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|transaction_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the transaction list, between 0 and [eos_ecom_get_transaction_count](ecom#eos_ecom_get_transaction_count) - 1.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

An opaque transaction handle, or `0` if the copy failed.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_copy_transaction_by_id

**Epic Online Services Function:** [EOS_Ecom_CopyTransactionById](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-copy-transaction-by-id)

Retrieves a transaction handle by its transaction ID (as reported in
[EpicEcomCheckoutCallbackInfo](ecom#epicecomcheckoutcallbackinfo)'s `transaction_id`). Release it with
[eos_ecom_transaction_release](ecom#eos_ecom_transaction_release) once you're done with it.

<br>

**Syntax:**

> ```gml
> eos_ecom_copy_transaction_by_id(local_user_id, transaction_id)
> ```

|Argument|Type|Description|
|----|----|----|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user.|
|transaction_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The transaction ID to look up.|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

An opaque transaction handle, or `0` if the copy failed.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_transaction_get_transaction_id

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetTransactionId](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-transaction-get-transaction-id)

Returns the transaction ID of the given transaction handle.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_get_transaction_id(tx_handle_id)
> ```

|Argument|Type|Description|
|----|----|----|
|tx_handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A transaction handle from [eos_ecom_copy_transaction_by_index](ecom#eos_ecom_copy_transaction_by_index) or [eos_ecom_copy_transaction_by_id](ecom#eos_ecom_copy_transaction_by_id).|

<br>

**Returns:**

> [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)

Returns an empty string `""` if `tx_handle_id` is invalid.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_transaction_get_entitlements_count

**Epic Online Services Function:** [EOS_Ecom_Transaction_GetEntitlementsCount](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-transaction-get-entitlements-count)

Returns the number of entitlements granted by the given transaction.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_get_entitlements_count(tx_handle_id)
> ```

|Argument|Type|Description|
|----|----|----|
|tx_handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A transaction handle from [eos_ecom_copy_transaction_by_index](ecom#eos_ecom_copy_transaction_by_index) or [eos_ecom_copy_transaction_by_id](ecom#eos_ecom_copy_transaction_by_id).|

<br>

**Returns:**

> [Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

Returns `0` if `tx_handle_id` is invalid.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_transaction_copy_entitlement_by_index

**Epic Online Services Function:** [EOS_Ecom_Transaction_CopyEntitlementByIndex](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-transaction-copy-entitlement-by-index)

Fetches an entitlement granted by the given transaction, by index.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_copy_entitlement_by_index(tx_handle_id, index)
> ```

|Argument|Type|Description|
|----|----|----|
|tx_handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|A transaction handle from [eos_ecom_copy_transaction_by_index](ecom#eos_ecom_copy_transaction_by_index) or [eos_ecom_copy_transaction_by_id](ecom#eos_ecom_copy_transaction_by_id).|
|index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index into the transaction's entitlement list, between 0 and [eos_ecom_transaction_get_entitlements_count](ecom#eos_ecom_transaction_get_entitlements_count) - 1.|

<br>

**Returns:**

> [EpicEcomEntitlement](ecom#epicecomentitlement)

Returns `undefined` if `tx_handle_id` is invalid or `index` is out of range.

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# eos_ecom_transaction_release

**Epic Online Services Function:** [EOS_Ecom_Transaction_Release](https://dev.epicgames.com/docs/api-ref/functions/eos-ecom-transaction-release)

Releases a transaction handle obtained from [eos_ecom_copy_transaction_by_index](ecom#eos_ecom_copy_transaction_by_index) or
[eos_ecom_copy_transaction_by_id](ecom#eos_ecom_copy_transaction_by_id). Using the handle after release is invalid.

> [!NOTE]
>
>  Any transaction handles still outstanding when the platform shuts down are released automatically.

<br>

**Syntax:**

> ```gml
> eos_ecom_transaction_release(tx_handle_id)
> ```

|Argument|Type|Description|
|----|----|----|
|tx_handle_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The transaction handle to release.|

<br>

**Returns:**

> N/A

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicOwnershipStatus

**Epic Online Services Enum:** [EOS_EOwnershipStatus](https://dev.epicgames.com/docs/api-ref/enums/eos-e-ownership-status)

Whether a catalog item is owned by the local user, as reported by [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership).

These constants are referenced by the following structs:

* [EpicEcomItemOwnership](ecom#epicecomitemownership)

<br>

|Member|Description|
|----|----|
|`NotOwned`|The catalog item is not owned by the local user.|
|`Owned`|The catalog item is owned by the local user.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomItemType

**Epic Online Services Enum:** [EOS_EEcomItemType](https://dev.epicgames.com/docs/api-ref/enums/eos-e-ecom-item-type)

The kind of a [EpicEcomCatalogItem](ecom#epicecomcatalogitem).

These constants are referenced by the following structs:

* [EpicEcomCatalogItem](ecom#epicecomcatalogitem)

<br>

|Member|Description|
|----|----|
|`Durable`|A durable item, owned permanently once purchased.|
|`Consumable`|A consumable item, whose entitlement can be redeemed/decremented via [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements).|
|`Other`|An item that isn't a durable or consumable (e.g. a subscription).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicCheckoutOrientation

**Epic Online Services Enum:** [EOS_Ecom_ECheckoutOrientation](https://dev.epicgames.com/docs/api-ref/enums/eos-ecom-e-checkout-orientation)

The preferred screen orientation for the checkout overlay.

> [!NOTE]
>
>  This extension always requests `Default` - there is currently no way to override it from GML.

<br>

|Member|Description|
|----|----|
|`Default`|Use the platform's default orientation.|
|`Portrait`|Prefer portrait orientation.|
|`Landscape`|Prefer landscape orientation.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomEntitlement

A single entitlement owned by the local user.

This struct is referenced by the following functions:

* [eos_ecom_copy_entitlement_by_index](ecom#eos_ecom_copy_entitlement_by_index)
* [eos_ecom_copy_entitlement_by_name_and_index](ecom#eos_ecom_copy_entitlement_by_name_and_index)
* [eos_ecom_copy_entitlement_by_id](ecom#eos_ecom_copy_entitlement_by_id)
* [eos_ecom_transaction_copy_entitlement_by_index](ecom#eos_ecom_transaction_copy_entitlement_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The name of the entitlement.|
|entitlement_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique ID of this specific entitlement instance.|
|catalog_item_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item ID this entitlement is associated with.|
|server_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of this entitlement on the server, used with the transaction API.|
|redeemed|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether this entitlement has already been redeemed.|
|end_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|POSIX timestamp the entitlement expires at, or `-1` if it doesn't expire.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomItemOwnership

A single catalog item's ownership status, as returned by [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership).

This struct is referenced by the following functions:

* [eos_ecom_copy_item_ownership_at_index](ecom#eos_ecom_copy_item_ownership_at_index)

<br>

|Member|Type|Description|
|----|----|----|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item ID.|
|ownership_status|[EpicOwnershipStatus](ecom#epicownershipstatus)|Whether the local user owns this item.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomSandboxIdItemOwnership

A single sandbox's ownership result, as returned by [eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids).

This struct is referenced by the following functions:

* [eos_ecom_copy_sandbox_ownership_at_index](ecom#eos_ecom_copy_sandbox_ownership_at_index)

<br>

|Member|Type|Description|
|----|----|----|
|sandbox_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The sandbox ID this result is for.|
|owned_catalog_item_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item IDs owned by the local user within<br>this sandbox. An empty array if none are owned.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomCatalogOffer

A single purchasable offer from the catalog.

This struct is referenced by the following functions:

* [eos_ecom_copy_offer_by_index](ecom#eos_ecom_copy_offer_by_index)
* [eos_ecom_copy_offer_by_id](ecom#eos_ecom_copy_offer_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|server_index|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Index of this offer on the server.|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product namespace this offer belongs to.|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The offer's unique ID.|
|title_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized title of the offer.|
|description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized short description of the offer.|
|long_description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized long description of the offer.|
|currency_code|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The 3-letter ISO 4217 currency code for the offer's price.|
|price_result|[EpicResult](general#epicresult)|Whether pricing information is available for this offer.|
|discount_percentage|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The discount percentage currently applied, `0`-`100`.|
|expiration_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|POSIX timestamp the offer expires at, or `-1` if it doesn't expire.|
|purchase_limit|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The maximum number of times this offer can be purchased, or `-1` if unlimited.|
|available_for_purchase|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the offer is currently purchasable, as `1`/`0`.|
|original_price64|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The pre-discount price, in the smallest currency unit (e.g. cents), as<br>a fixed-point value using `decimal_point`.|
|current_price64|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current (possibly discounted) price, same units as `original_price64`.|
|decimal_point|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of decimal digits `original_price64`/`current_price64` are scaled by.|
|release_date_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|POSIX timestamp the offer's item releases, or `-1` if not applicable.|
|effective_date_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|POSIX timestamp the offer's price became effective, or `-1` if not applicable.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomCatalogItem

A single catalog item included in an offer.

This struct is referenced by the following functions:

* [eos_ecom_copy_offer_item_by_index](ecom#eos_ecom_copy_offer_item_by_index)
* [eos_ecom_copy_item_by_id](ecom#eos_ecom_copy_item_by_id)

<br>

|Member|Type|Description|
|----|----|----|
|catalog_namespace|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The product namespace this item belongs to.|
|id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The catalog item's unique ID.|
|entitlement_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement name granted when this item is owned.|
|title_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized title of the item.|
|description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized short description of the item.|
|long_description_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized long description of the item.|
|technical_details_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized technical details of the item.|
|developer_text|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized name of the item's developer.|
|item_type|[EpicEcomItemType](ecom#epicecomitemtype)|The kind of item this is.|
|entitlement_end_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|POSIX timestamp the granted entitlement expires at, or `-1` if it doesn't expire.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomKeyImageInfo

A single key image (artwork) associated with an offer or catalog item.

This struct is referenced by the following functions:

* [eos_ecom_copy_offer_image_info_by_index](ecom#eos_ecom_copy_offer_image_info_by_index)
* [eos_ecom_copy_item_image_info_by_index](ecom#eos_ecom_copy_item_image_info_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The image's type/slot name (e.g. `"Thumbnail"`).|
|url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL the image can be downloaded from.|
|width|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The image width, in pixels.|
|height|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The image height, in pixels.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomCatalogRelease

A single release record for a catalog item, describing which app builds/platforms it's compatible with.

This struct is referenced by the following functions:

* [eos_ecom_copy_item_release_by_index](ecom#eos_ecom_copy_item_release_by_index)

<br>

|Member|Type|Description|
|----|----|----|
|compatible_app_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The compatible application IDs.|
|compatible_platforms|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The compatible platform names.|
|release_note|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Localized release note text for this release.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomQueryOwnershipCallbackInfo

Result of [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership).

This struct is referenced by the following functions:

* [eos_ecom_query_ownership](ecom#eos_ecom_query_ownership)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this result is for.|
|item_ownership_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of ownership records now cached - see [eos_ecom_get_item_ownership_count](ecom#eos_ecom_get_item_ownership_count).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomQueryOwnershipBySandboxIdsCallbackInfo

Result of [eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids).

This struct is referenced by the following functions:

* [eos_ecom_query_ownership_by_sandbox_ids](ecom#eos_ecom_query_ownership_by_sandbox_ids)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Product User ID of the local user this result is for.|
|sandbox_ownership_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of sandbox ownership records now cached - see [eos_ecom_get_sandbox_ownership_count](ecom#eos_ecom_get_sandbox_ownership_count).|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomQueryOwnershipTokenCallbackInfo

Result of [eos_ecom_query_ownership_token](ecom#eos_ecom_query_ownership_token).

This struct is referenced by the following functions:

* [eos_ecom_query_ownership_token](ecom#eos_ecom_query_ownership_token)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this result is for.|
|ownership_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The ownership proof token. Empty on failure.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomQueryEntitlementsCallbackInfo

Result of [eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements).

This struct is referenced by the following functions:

* [eos_ecom_query_entitlements](ecom#eos_ecom_query_entitlements)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this result is for.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomQueryEntitlementTokenCallbackInfo

Result of [eos_ecom_query_entitlement_token](ecom#eos_ecom_query_entitlement_token).

This struct is referenced by the following functions:

* [eos_ecom_query_entitlement_token](ecom#eos_ecom_query_entitlement_token)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this result is for.|
|entitlement_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The entitlement proof token. Empty on failure.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomQueryOffersCallbackInfo

Result of [eos_ecom_query_offers](ecom#eos_ecom_query_offers).

This struct is referenced by the following functions:

* [eos_ecom_query_offers](ecom#eos_ecom_query_offers)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this result is for.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomCheckoutCallbackInfo

Result of [eos_ecom_checkout](ecom#eos_ecom_checkout).

This struct is referenced by the following functions:

* [eos_ecom_checkout](ecom#eos_ecom_checkout)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the checkout flow.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this result is for.|
|transaction_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The resulting transaction ID on success. Pass this to<br>[eos_ecom_copy_transaction_by_id](ecom#eos_ecom_copy_transaction_by_id) to inspect the granted entitlements.|

<br>


---

<p align="right"><a href="#top">Back To Top</a></p>

# EpicEcomRedeemEntitlementsCallbackInfo

Result of [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements).

This struct is referenced by the following functions:

* [eos_ecom_redeem_entitlements](ecom#eos_ecom_redeem_entitlements)

<br>

|Member|Type|Description|
|----|----|----|
|result_code|[EpicResult](general#epicresult)|The result of the operation.|
|local_user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The Epic Account ID of the local user this result is for.|
|redeemed_count|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of entitlements redeemed - see [eos_ecom_get_last_redeemed_entitlements_count](ecom#eos_ecom_get_last_redeemed_entitlements_count).|

<br>


---
