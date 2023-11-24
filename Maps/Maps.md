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

| Parameters | Type   | Error Type | Explanation | Error explanation                 |
| ---------- | ------ | ---------- | ----------- | --------------------------------- |
| id         | string | invalidid  | ID for map. | Returns when ID is empty or null. |

### Returns

| Status         | Status type | Type    | Explanation                                     |
| -------------- | ----------- | ------- | ----------------------------------------------- |
| invalidid      | error       | string  | Refer to usage.                                 |
| false          | error       | boolean | Returns when map with provided ID is not found. |
| fetcherror     | error       | string  | Refer to fetcherror in page.                    |
| unhandlederror | error       | string  | Refer to unhandederror in page.                 |
| true           | success     | boolean | Returns when map has been found.                |

# getMapInfoFromList()
