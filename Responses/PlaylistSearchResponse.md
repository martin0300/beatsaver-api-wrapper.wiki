# Info

Can be returned by methods:

-   [getLatestPlaylists()](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Playlists#getlatestplaylists)
-   [searchPlaylists()](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Playlists#searchplaylists)
-   [getPlaylistsByUserID()](https://github.com/martin0300/beatsaver-api-wrapper/wiki/Playlists#getplaylistsbyuserid)

For more detailed information see PlaylistSearchResponse model at [BeatSaver API Docs](https://api.beatsaver.com/docs/index.html?url=./swagger.json#/definitions/PlaylistSearchResponse). (bottom of the page)

# Example response

```json
{
    "docs": [
        {
            "config": {},
            "createdAt": "2023-12-22T16:30:31.255Z",
            "curatedAt": "2023-12-22T16:30:31.255Z",
            "curator": {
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
                    "firstUpload": "2023-12-22T16:30:31.255Z",
                    "lastUpload": "2023-12-22T16:30:31.255Z",
                    "rankedMaps": 0,
                    "totalDownvotes": 0,
                    "totalMaps": 0,
                    "totalUpvotes": 0
                },
                "suspendedAt": "2023-12-22T16:30:31.255Z",
                "testplay": true,
                "type": "DISCORD",
                "uniqueSet": true,
                "uploadLimit": 0,
                "verifiedMapper": true
            },
            "deletedAt": "2023-12-22T16:30:31.255Z",
            "description": "string",
            "downloadURL": "string",
            "name": "string",
            "owner": {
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
                    "firstUpload": "2023-12-22T16:30:31.255Z",
                    "lastUpload": "2023-12-22T16:30:31.255Z",
                    "rankedMaps": 0,
                    "totalDownvotes": 0,
                    "totalMaps": 0,
                    "totalUpvotes": 0
                },
                "suspendedAt": "2023-12-22T16:30:31.255Z",
                "testplay": true,
                "type": "DISCORD",
                "uniqueSet": true,
                "uploadLimit": 0,
                "verifiedMapper": true
            },
            "playlistId": 0,
            "playlistImage": "string",
            "playlistImage512": "string",
            "songsChangedAt": "2023-12-22T16:30:31.255Z",
            "stats": {
                "avgScore": {},
                "downVotes": 0,
                "mapperCount": 0,
                "maxNps": 0,
                "maxNpsTwoDP": 0,
                "minNps": 0,
                "minNpsTwoDP": 0,
                "scoreOneDP": {},
                "totalDuration": 0,
                "totalMaps": 0,
                "upVotes": 0
            },
            "type": "Private",
            "updatedAt": "2023-12-22T16:30:31.255Z"
        }
    ]
}
```
