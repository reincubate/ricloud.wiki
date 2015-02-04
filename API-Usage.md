# API Usage

> This document is currently being updated!

## Authentication

All communication with the API must be authenticated using `Basic` HTTP authentication, with the username / password combination being credentials supplied by Reincubate.

```
curl https://api.icloudextractor.com/ -u username:password
```

## API Version

The version of the API to be requested is set via the the `Accept` header.

    Accept: application/vnd.icloud-api.v2

## Communication

All data should be communicated as `json`.

When an unexpected error occurs the server will respond with a `json` object containing the the error message and any additional information.

```
Example error

{
    "error": "error-code",
    "data": {
       ...
    }
}

```


### Log In

Successfully logging into the iCloud will result in a list of devices that can be accessed. If the account has two factor authentication enabled then we will be required to challenge a device and then submit the resulting challenge.

```
$ curl -X POST https://api.icloudextractor.com/c/log-in/ -u username:password

status: 200
{
    "key": "########-####-####-####-############",
    "devices": {
        "<DEVICE_ID>": {
            "latest-backup": "2011-01-01 00:00:00.000000", 
            "model": "N90AP", 
            "device_name": "iPhone 4 iOS7", 
            "colour": "black", 
            "name": "iPhone 4"

        }
    }
}

status: 409
{
    "error": "2fa-required",
    "data": {
        "key": "########-####-####-####-############",
        "trustedDevices": [
            "********02"
        ]
    }
}
```

#### 2FA Challenge

From a list of available devices supplied via `trustedDevices` we must pick one to challenge.

```
curl -X POST https://api.icloudextractor.com/c/perform-2fa-challenge/ -u username:password -d 'key=<KEY>&challange=<TRUSTED_DEVICE>'
```

Once a challenge has been sent, the result must then be submitted

```
curl -X POST https://api.icloudextractor.com/c/submit-2fa-challenge/ -u username:password -d 'key=<KEY>&code=<CODE>'
```

The response from a successful code submission will be the same as the initial log in request.

## Data Extraction

Once we've successfully authenticated against iCloud, we can now access components of the backup. Depending on your account with Reincubate you will have access to different data, currently we support the following:

* SMS (1)
* Photos (2)
* Browser History (4)
* Call History (8)
* Contacts (16)
* Installed Apps (32)
* Web Contacts (64)

To request different pieces of data the client must submit a mask of the data it requires. If for example, the client wishes to extract contacts and photos, then the mask would be 18 (16 & 2).

We can change the start point of data to return by specifying the `since` parameter. Please note that this must be greater than `1900-01-01 00:00:00.000000`.

```
curl -X POST https://api.icloudextractor.com/c/download-data/ -u username:password -d 'key=<KEY>&mask=<DATA_MASK>&since=<SINCE>&device=<DEVICE_ID>'

{
    'installed_apps': {
         ...
    },
    ...
}
```
