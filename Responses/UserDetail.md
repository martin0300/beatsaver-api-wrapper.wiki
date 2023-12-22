# Info

Can be returned by methods:

-   [getUserByID()](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Users#getuserbyid)
-   [getUsersFromIDList()](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Users#getusersfromidlist)
-   [getUserByName()](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Users#getuserbyname)

For more detailed information see UserDetail model at [BeatSaver API Docs](https://api.beatsaver.com/docs/index.html?url=./swagger.json#/definitions/UserDetail). (bottom of the page)

# Example response

```json
{
    "admin": true,
    "avatar": "string",
    "curator": true,
    "curatorTab": true,
    "description": "string",
    "email": "string",
    "followData": {
        "curation": true,
        "followers": 0,
        "following": true,
        "follows": 0,
        "upload": true
    },
    "hash": "string",
    "id": 0,
    "name": "string",
    "patreon": "None",
    "playlistUrl": "string",
    "stats": {
        "avgBpm": {},
        "avgDuration": {},
        "avgScore": {},
        "diffStats": {
            "easy": 0,
            "expert": 0,
            "expertPlus": 0,
            "hard": 0,
            "normal": 0,
            "total": 0
        },
        "firstUpload": "2023-12-22T16:05:30.625Z",
        "lastUpload": "2023-12-22T16:05:30.625Z",
        "rankedMaps": 0,
        "totalDownvotes": 0,
        "totalMaps": 0,
        "totalUpvotes": 0
    },
    "suspendedAt": "2023-12-22T16:05:30.625Z",
    "testplay": true,
    "type": "DISCORD",
    "uniqueSet": true,
    "uploadLimit": 0,
    "verifiedMapper": true
}
```
