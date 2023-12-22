# Vote

This page is documentation for the Vote API for BeatSaver. All methods return an object with a status and data property. The data property always returns the raw api data when the call is successful. **This might change in later versions.** Wrapper is imported as bsAPI in all examples. For more information refer to [responses](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Responses).

# Common return values

## unhandledError

Returns when the library runs into an unhandled error. **This only raises an error when debug is enabled/in the beta branch. This behaviour is disabled in the release/main branch. When debug is disabled it returns an unhandlederror status and the error data in the data property.** Please report these unhandled errors into the issue tracker in the project repository.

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

## getVotes()

Gets votes since a set date.

### Usage

| Parameters | Type   | Explanation                                                          | Limitations                               | Required | Default value |
| ---------- | ------ | -------------------------------------------------------------------- | ----------------------------------------- | -------- | ------------- |
| since      | string | Return maps voted since this date. Format: YYYY-MM-DDTHH:MM:SS+00:00 | Minimum year is 1970 and maximum is 9999. | yes      |

### Returns

| Status         | Status type | Type    | Explanation                                           | Related parameter |
| -------------- | ----------- | ------- | ----------------------------------------------------- | ----------------- |
| invaliddate    | error       | string  | Returns when since date is not in the correct format. | since             |
| fetcherror     | error       | string  | Refer to fetcherror in common return values.          |
| unhandlederror | error       | string  | Refer to unhandederror in common return values.       |
| false          | error       | boolean | Returns when no maps are found since the since date.  |
| true           | success     | boolean | Returns when maps are found since the since date.     |

### Example

#### Usage

```js
var response = await bsAPI.getVotes("2021-10-20T15:30:00+00:00");
```

#### Response

Refer to [responses page](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Responses). Response data type: [ListOfVoteSummary](https://github.com/martin0300/beatsaver-api-wrapper/wiki/ListOfVoteSummary)
