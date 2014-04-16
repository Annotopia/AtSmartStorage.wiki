Smart Storage supports access control by allowing each annotation to carry the permission info that determines who can see, comment on or edit that annotation. 

Following the example of the [Annotator.js permissions plugin](http://docs.annotatorjs.org/en/latest/plugins/permissions.html), Smart Storage allows for four levels of permissions:

* **read**: Who can view the annotation
* **update**: Who can edit the annotation
* **delete**: Who can delete the annotation
* **admin**: Who can change these permissions on the annotation

So the permissions can be specified as follows:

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

## Examples

### Fully public annotation

Everyone can see the annotation but only the author can update (edit), delete or administer the annotation.

    {
        ...
        "@type": "oa:Annotation",
        ...
        "permissions": {
            "read": [],
            "admin": ['userauthorid'],
            "update": ['userauthorid'],
            "delete": ['userauthorid']
        }
    }
