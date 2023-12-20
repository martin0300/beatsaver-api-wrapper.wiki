# Search

This page is documentation for the Search API for BeatSaver. All methods return an object with a status and data property. The data property always returns the raw api data when the call is successful. **This might change in later versions.**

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

## searchMaps()

Searches maps according to filters on BeatSaver.

### Usage

| Parameters | Type   | Explanation                 | Limitations                         | Required | Default value |
| ---------- | ------ | --------------------------- | ----------------------------------- | -------- | ------------- |
| page       | number | Page of the search results. | Cannot be more than 18 characters.  | no       | 0             |
| query      | string | Search query for levels.    |                                     | no       | null          |
| filters    | object | Filters for search results. | Can only be as the provided format. | no       | null          |

### Filters usage

| Parameters  | Type    | Explanation                                                             | Limitations                                                           | Required | Default value |
| ----------- | ------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------- | -------- | ------------- |
| automapper  | boolean | Whether the map uses an automapper.                                     | Can only be these options: true = both, false = only ai, null = no ai | no       |               |
| chroma      | boolean | Whether the map uses chroma.                                            |                                                                       | no       |               |
| cinema      | boolean | Whether the map uses cinema.                                            |                                                                       | no       |
| curated     | boolean | Whether the map is curated.                                             |                                                                       | no       |
| fullSpread  | boolean | Whether the map is full spread.                                         |                                                                       | no       |
| me          | boolean | Whether the map is/uses me. I don't know what that is.                  |                                                                       | no       |
| noodle      | boolean | Whether the map uses noodle.                                            |                                                                       | no       |
| ranked      | boolean | Whether the map is ranked.                                              |                                                                       | no       |
| verified    | boolean | Whether the map is verified.                                            |                                                                       | no       |
| from        | string  | Return maps created after this date. Format: YYYY-MM-DDTHH:MM:SS+00:00  | Minimum year is 1970 and maximum is 9999.                             | no       |
| to          | string  | Return maps created before this date. Format: YYYY-MM-DDTHH:MM:SS+00:00 | Minimum year is 1970 and maximum is 9999.                             | no       |
| maxBpm      | number  | Maximum bpm of a map.                                                   |                                                                       | no       |
| minBpm      | number  | Minimum bpm of a map.                                                   |                                                                       | no       |
| maxDuration | number  | Maximum duration of a map.                                              | Cannot be more than 9 characters.                                     | no       |
| minDuration | number  | Minimum duration of a map.                                              | Cannot be more than 9 characters.                                     | no       |
| maxNps      | number  | Maximum nps of a map.                                                   |                                                                       | no       |
| minNps      | number  | Minimum nps of a map.                                                   |                                                                       | no       |
| maxRating   | number  | Maximum rating of a map.                                                |                                                                       | no       |
| minRating   | number  | Minimum rating of a map.                                                |                                                                       | no       |
| sortOrder   | string  | Order levels by sort option.                                            | Can only be these options: Latest, Relevance, Rating, Curated         | no       |
| tags        | object  | Whether the map has/doesn't have these tags.                            | Can only be as the provided format.                                   | no       |

### Tags usage

| Parameters | Type  | Explanation                                                                                                                   | Limitations                                                                          | Required | Default value |
| ---------- | ----- | ----------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | -------- | ------------- |
| excluded   | array | Tags that are excluded from the search results. Doesn't need "!".                                                             |                                                                                      | no       |
| tags       | array | Tags to search for.                                                                                                           |                                                                                      | no       |
| or         | array | Search for maps that have either the first or the second tag. Also can use exclude using "!" at the start of one of the tags. | Tags need to be in an array and most have two items in it. Example: ["tag1", "tag2"] | no       |
