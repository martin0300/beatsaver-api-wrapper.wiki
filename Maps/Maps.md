# Maps

This page is documentation for the Maps API for BeatSaver. All methods return an object with a status and data property. The data property always returns the raw api data when the call is successful. **This might change in later versions.**

# Common return values

## unhandledError

Returns when the library runs into an unhandled error. **This only raises an error when debug is enabled/in the beta branch. This behaviour is disabled in the release/main branch. When debug is disabled it returns an unhandlederror status and the error data in the data property.**

## fetchError

Returns when the library runs into some kind of network error. Also returns error data in the data property.

### Currently catched network errors

-   ERR_BAD_REQUEST (not always)
-   ENOTFOUND
-   ECONNREFUSED
-   ETIMEDOUT
-   ECONNRESET
-   ENETUNREACH

# Methods

## getMapInfo()

Returns information about the map with the ID that is provided.

### Usage

| Parameters | Type   | Explanation | Limitations | Required | Default value |
| ---------- | ------ | ----------- | ----------- | -------- | ------------- |
| id         | string | ID for map. |             | yes      |

### Returns

| Status         | Status type | Type    | Explanation                                     | Related parameter |
| -------------- | ----------- | ------- | ----------------------------------------------- | ----------------- |
| invalidid      | error       | string  | Returns when ID is empty or null.               | id                |
| false          | error       | boolean | Returns when map with provided ID is not found. |
| fetcherror     | error       | string  | Refer to fetcherror in common return values.    |
| unhandlederror | error       | string  | Refer to unhandederror in common return values. |
| true           | success     | boolean | Returns when map has been found.                |

## getMapInfoFromList()

Returns all maps that are in the provided array. Doesn't fail when some IDs are invalid.

### Usage

| Parameters | Type  | Explanation       | Limitations                        | Required | Default value |
| ---------- | ----- | ----------------- | ---------------------------------- | -------- | ------------- |
| idList     | array | Array of map IDs. | Array can't have more than 50 IDs. | yes      |

### Returns

| Status         | Status type | Type    | Explanation                                           | Related parameter |
| -------------- | ----------- | ------- | ----------------------------------------------------- | ----------------- |
| notanarray     | error       | string  | Returns when the provided parameter is not an array.  | idList            |
| emptyarray     | error       | string  | Returns when the provided array is empty.             | idList            |
| toolargearray  | error       | string  | Returns when the provided array has more than 50 IDs. | idList            |
| fetcherror     | error       | string  | Refer to fetcherror in common return values.          |
| unhandlederror | error       | string  | Refer to unhandederror in common return values.       |
| false          | error       | boolean | Returns when the provided array has no valid map IDs. |
| true           | success     | boolean | Returns when the provided array has valid map IDs.    |

## getMapInfoFromHashList()

Returns all maps that are in the provided array.
Similar to getMapInfoFromList() but uses map hashes instead of map IDs. Also doesn't fail when there are some invalid hashes.

### Usage

| Parameters | Type  | Explanation          | Limitations                           | Required | Default value |
| ---------- | ----- | -------------------- | ------------------------------------- | -------- | ------------- |
| hashList   | array | Array of map hashes. | Array can't have more than 50 hashes. | yes      |

### Returns

| Status         | Status type | Type    | Explanation                                              | Related parameter |
| -------------- | ----------- | ------- | -------------------------------------------------------- | ----------------- |
| notanarray     | error       | string  | Returns when the provided parameter is not an array.     | hashList          |
| emptyarray     | error       | string  | Returns when the provided array is empty.                | hashList          |
| toolargearray  | error       | string  | Returns when the provided array has more than 50 hashes. | hashList          |
| fetcherror     | error       | string  | Refer to fetcherror in common return values.             |
| unhandlederror | error       | string  | Refer to unhandederror in common return values.          |
| false          | error       | boolean | Returns when the provided array has no valid map hashes. |
| true           | success     | boolean | Returns when the provided array has valid map hashes.    |
