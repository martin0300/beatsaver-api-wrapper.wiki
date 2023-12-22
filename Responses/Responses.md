# Info

Here you can find all responses that the API can return.

# Wrapper response model

## General info

The API wrapper returns data in an object. The object has two properties: status and data. The status property is the wrapper success/error message. The data property contains raw API data or in case of a failure error data. **Error data is not always provided!** Error data is provided in case of a "invalidtags", "unhandledError" and "fetchError" responses.

## Error statuses

You can find error status explanations in the method's [documentation](https://github.com/martin0300/beatsaver-api-wrapper/wiki#documentation).

## Data responses

You can find all data responses that the API can return [here](#contents). This is also defined in the method's [documentation](https://github.com/martin0300/beatsaver-api-wrapper/wiki#documentation).

## Response example

**The data won't be MapDetail instead it will be the response model [MapDetail](https://github.com/martin0300/beatsaver-api-wrapper/wiki/MapDetail). This is just an example.**

```json
{"status": true, "data": MapDetail}
```

# Contents

-   [MapDetail](https://github.com/martin0300/beatsaver-api-wrapper/wiki/MapDetail)
-   [SearchResponse](https://github.com/martin0300/beatsaver-api-wrapper/wiki/SearchResponse)
-   [ListOfVoteSummary](https://github.com/martin0300/beatsaver-api-wrapper/wiki/ListOfVoteSummary)
-   [UserDetail](https://github.com/martin0300/beatsaver-api-wrapper/wiki/UserDetail)
-   [PlaylistSearchResponse](https://github.com/martin0300/beatsaver-api-wrapper/wiki/PlaylistSearchResponse)
-   [PlaylistPage](https://github.com/martin0300/beatsaver-api-wrapper/wiki/PlaylistPage)
