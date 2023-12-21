# Playlists

This page is documentation for the Playlists API for BeatSaver. All methods return an object with a status and data property. The data property always returns the raw api data when the call is successful. **This might change in later versions.**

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

## getLatestPlaylists()

Gets latest uploaded playlists. You can also specify before and after dates and sort options.

### Usage

| Parameters | Type   | Explanation                                                 | Limitations                               | Required | Default value |
| ---------- | ------ | ----------------------------------------------------------- | ----------------------------------------- | -------- | ------------- |
| before     | string | Return maps created before this date.                       | Minimum year is 1970 and maximum is 9999. | no       | null          |
| after      | string | Return maps created after this date.                        | Minimum year is 1970 and maximum is 9999. | no       | null          |
| sort       | string | Sort maps by sort option. (UPDATED, SONGS_UPDATED, CREATED) | Must be one of the provided sort options. | no       | null          |

### Returns

| Status            | Status type | Type   | Explanation                                                | Related parameter |
| ----------------- | ----------- | ------ | ---------------------------------------------------------- | ----------------- |
| invalidbeforedate | error       | string | Returns when before date is not in the correct format.     | before            |
| invalidafterdate  | error       | string | Returns when after date is not in the correct format.      | after             |
| invalidsort       | error       | string | Returns when sort is not one of the provided sort options. | sort              |
| fetcherror        | error       | string | Refer to fetcherror in common return values.               |
| unhandlederror    | error       | string | Refer to unhandederror in common return values.            |
| false             | error       | string | Returns if no playlists are found.                         |
| true              | success     | string | Returns if playlists are found.                            |
