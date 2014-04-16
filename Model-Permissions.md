Smart Storage supports access control by allowing each annotation to carry the permission info that determines who can see, comment on or edit that annotation. 

The permissions can be specified as follows

    {
        ...
        "@type": "oa:Annotation",
        ...
        "permissions": {
            "read": [..ids..],
            "admin": [..ids..],
            "update": [..ids..],
            "delete": [..ids..]
        }
    }