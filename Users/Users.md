# Users

This page is documentation for the Users API for BeatSaver. All methods return an object with a status and data property. The data property always returns the raw api data when the call is successful. **This might change in later versions.** Wrapper is imported as bsAPI in all examples. For more information refer to [responses](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Responses).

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

## getUserByID()

Gets registered user's account linked to the ID.

### Usage

| Parameters | Type   | Explanation                          | Limitations                       | Required | Default value |
| ---------- | ------ | ------------------------------------ | --------------------------------- | -------- | ------------- |
| userID     | number | ID for registered user on BeatSaver. | Cannot be more than 9 characters. | yes      |

### Returns

| Status         | Status type | Type    | Explanation                                      | Related parameter |
| -------------- | ----------- | ------- | ------------------------------------------------ | ----------------- |
| invalidid      | error       | string  | Returns when userID is not a number.             | userID            |
| toolongid      | error       | string  | Returns when userID is longer than 9 characters. | userID            |
| fetcherror     | error       | string  | Refer to fetcherror in common return values.     |
| unhandlederror | error       | string  | Refer to unhandederror in common return values.  |
| false          | error       | boolean | Returns when user is not found.                  |
| true           | success     | boolean | Returns when user has been found.                |

### Example

#### Usage

Example userID:

-   userID 58338: Joetastic (https://beatsaver.com/profile/58338)

```js
var response = await bsAPI.getUserByID(58338);
```

#### Response

Refer to [responses page](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Responses). Response data type: [UserDetail](https://github.com/martin0300/beatsaver-api-wrapper/wiki/UserDetail)

## getUsersFromIDList()

Gets user accounts from an array of user IDs.

### Usage

| Parameters | Type  | Explanation        | Limitations                         | Required | Default value |
| ---------- | ----- | ------------------ | ----------------------------------- | -------- | ------------- |
| idList     | array | Array of user IDs. | Array can't have more than 664 IDs. | yes      |

### Returns

| Status         | Status type | Type    | Explanation                                            | Related parameter |
| -------------- | ----------- | ------- | ------------------------------------------------------ | ----------------- |
| notanarray     | error       | string  | Returns when the provided parameter is not an array.   | idList            |
| emptyarray     | error       | string  | Returns when the provided array is empty.              | idList            |
| toolargearray  | error       | string  | Returns when the provided array has more than 664 IDs. | idList            |
| fetcherror     | error       | string  | Refer to fetcherror in common return values.           |
| unhandlederror | error       | string  | Refer to unhandederror in common return values.        |
| false          | error       | boolean | Returns when the provided array has no valid userIDs.  |
| true           | success     | boolean | Returns when the provided array has valid userIDs.     |

### Example

#### Usage

Example userIDs:

-   userID 58338: Joetastic (https://beatsaver.com/profile/58338)
-   userID 171598: martin0300 (https://beatsaver.com/profile/171598)

```js
var response = await bsAPI.getUsersFromIDList([58338, 171598]);
```

#### Response

Refer to [responses page](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Responses). Response data type: [UserDetail](https://github.com/martin0300/beatsaver-api-wrapper/wiki/UserDetail)

## getUserByName()

Gets registered user's account linked to the username.

### Usage

| Parameters | Type   | Explanation                                | Limitations | Required | Default value |
| ---------- | ------ | ------------------------------------------ | ----------- | -------- | ------------- |
| username   | string | Username for registered user on BeatSaver. |             | yes      |

### Returns

| Status         | Status type | Type    | Explanation                                       | Related parameter |
| -------------- | ----------- | ------- | ------------------------------------------------- | ----------------- |
| invalidname    | error       | string  | Returns when username is an empty string or null. | username          |
| fetcherror     | error       | string  | Refer to fetcherror in common return values.      |
| unhandlederror | error       | string  | Refer to unhandederror in common return values.   |
| false          | error       | boolean | Returns when user is not not found.               |
| true           | success     | boolean | Returns when user has been found.                 |

### Example

#### Usage

Example username:

-   Joetastic (https://beatsaver.com/profile/58338)

```js
var response = await bsAPI.getUserByName("Joetastic");
```

#### Response

Refer to [responses page](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Responses). Response data type: [UserDetail](https://github.com/martin0300/beatsaver-api-wrapper/wiki/UserDetail)
