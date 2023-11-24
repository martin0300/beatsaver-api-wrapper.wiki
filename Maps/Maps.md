# Maps

This page is documentation for the Maps API for BeatSaver. All methods return an object with a status and data property. The data property always returns the raw api data when the call is successful. **This might change in later versions.**

# getMapInfo()

Returns information about the map with the ID that is provided.

## Usage

| Parameters | Type   | Error Type | Explanation | Error explanation                 |
| ---------- | ------ | ---------- | ----------- | --------------------------------- |
| id         | string | invalidid  | ID for map. | Returns when ID is empty or null. |

## Returns

| Status         | Status type | Type    | Explanation                                     |
| -------------- | ----------- | ------- | ----------------------------------------------- |
| invalidid      | error       | string  | Refer to usage.                                 |
| false          | error       | boolean | Returns when map with provided ID is not found. |
| fetcherror     | error       | string  | Refer to fetcherror in page.                    |
| unhandlederror | error       | string  | Refer to unhandederror in page.                 |
| true           | success     | boolean | Returns when map has been found.                |
