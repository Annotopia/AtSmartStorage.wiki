Smart Storage supports access control by allowing each annotation to carry the permission info that determines who can see, comment on or edit that annotation. 

Following the example of the [Annotator.js permissions plugin](http://docs.annotatorjs.org/en/latest/plugins/permissions.html), the permissions can be specified as follows:

    {
        ...
        "@type": "oa:Annotation",
        ...
        "permissions": {
            "read": [..IDs..],
            "admin": [..IDs..],
            "update": [..IDs..],
            "delete": [..IDs..]
        }
    }

Where:
* IDs can be IDs of users and/or groups.
* an empty array (no IDs) means that anyone can perform that action.  
