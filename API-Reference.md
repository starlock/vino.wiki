# Vine.app API Reference

The one and only public documentation of Vine.app 1.0.3

## Popular timeline

    https://vines.s3.amazonaws.com/static/popular.json

## Common headers

    user-agent: com.vine.iphone/1.0.3 (unknown, iPhone OS 6.1.0, iPhone, Scale/2.000000)
    vine-session-id: <userid>-1231ed86-80a0-4f07-9389-b03199690f73
    accept-language: en, sv, fr, de, ja, nl, it, es, pt, pt-PT, da, fi, nb, ko, zh-Hans, zh-Hant, ru, pl, tr, uk, ar, hr, cs, el, he, ro, sk, th, id, ms, en-GB, ca, hu, vi, en-us;q=0.8

## Login

    POST https://api.vineapp.com/users/authenticate

### Post data

    username=xxx@example.com
    deviceToken=xxx
    password=xxx

### Response

    {
        "code": "",
        "data": {
            "username": "Bill",
            "userId": xxx,
            "key": "xxx-0cdcbc55-685b-453a-a421-1b66e1d54d6a"
        },
        "success": true,
        "error": ""
    }

## Logout

    DELETE https://api.vineapp.com/users/authenticate

### Response

    {"code": "", "data": {}, "success": true, "error": ""}

## Get Tag

    GET https://api.vineapp.com/timelines/tags/<tag>

### Response

    {
        "code": "",
        "data": {
            "count": 18,
            "records": [{
                "username": "Alex",
                "videoLowURL": "http://vines.s3.amazonaws.com/videos_500k/4C661F55-7836-439A-9A1C-20D1F7B93A4D-4037-00000258397B6E18_1.0.3. mp4?versionId=gq6LxdxP8okJliUFev5zvETn7Xk7_WAI",
                "liked": false,
                "postToTwitter": 0,
                "videoUrl": "http://vines.s3.amazonaws.com/videos/4C661F55-7836-439A-9A1C-20D1F7B93A4D-4037-00000258397B6E18_1.0.3. mp4?versionId=MQADrr3uVdIuMaPDSn0f2eolBGA2KBCF",
                "description": "My #design project. The theme for my calander is #mustaches #tribalprint #pattern and #handmade",
                "created": "2013-01-29T13:51:02.000000",
                "avatarUrl": "http://vines.s3.amazonaws.com/avatars/4A018ACF-FFDA-4A54-BF11-60ED4B989540-3586-000001A49A3F8A58. jpg?versionId=DIZg6F7hLMsdma1RoqjO6ZVGFs0Ovt8F",
                "userId": 123456789,
                "comments": {
                    "count": 0,
                    "records": [],
                    "nextPage": null,
                    "previousPage": null,
                    "size": 10
                },
                "thumbnailUrl": "http://vines.s3.amazonaws.com/thumbs/4C661F55-7836-439A-9A1C-20D1F7B93A4D-4037-00000258397B6E18_1.0.3.mp4. jpg?versionId=Y1xhPATvT4gdxkeBMBTafWLGpOUaxMDj",
                "foursquareVenueId": null,
                "likes": {
                    "count": 0,
                    "records": [],
                    "nextPage": null,
                    "previousPage": null,
                    "size": 10
                },
                "postToFacebook": 0,
                "promoted": 0,
                "verified": 0,
                "postId": 123456789,
                "explicitContent": 0,
                "tags": [{
                    "tagId": 123456789,
                    "tag": "design"
                }, {
                    "tagId": 123456789,
                    "tag": "handmade"
                }],
                "location": null
            }],
            "nextPage": null,
            "previousPage": null,
            "size": 20
        },
        "success": true,
        "error": ""
    }

## Get Notifications

    GET https://api.vineapp.com/users/<userid>/pendingNotificationsCount

### Empty Response

    {
        "code": "",
        "data": 1,
        "success": true,
        "error": ""
    }

### Response

    {
        "code": "",
        "data": {
            "count": 1,
            "records": [{
                "body": "<: user | vine://user-id/123456789 :>some user<:> is now following you!",
                "displayUserId": 123456789,
                "thumbnailUrl": null,
                "verified": 0,
                "avatarUrl": "https://vines.s3.amazonaws.com/avatars/123456789.jpg",
                "notificationTypeId": 1,
                "created": "2013-01-29T12:16:06.000000",
                "userId": 123456789,
                "displayAvatarUrl": "https://vines.s3.amazonaws.com/avatars/123456789.jpg",
                "notificationId": 123456789,
                "postId": null
            }],
            "nextPage": null,
            "previousPage": null,
            "size": 250
        },
        "success": true,
        "error": ""
    }
