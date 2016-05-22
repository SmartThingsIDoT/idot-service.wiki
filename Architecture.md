## Smartthings Hackathon Ideas
* [Problem Domain](#focus)
* [iF IDoT Architecture](#architecture)
* [SmartThings IDP Project](#idp-project)
* [SmartApp Web Service](#web-service)
* [SmartThings IDoT Service](#idot-service)
* [SmartThings IDoT Client](#idot-client)

## <a name="focus"></a>Problem Domain
* cloud connected devices
* identity of things
* bring your own identity

How can an IoT device be attached to a user?

How can **any** IoT device be attached to **any** user?

How can any IoT device be **shared** with multiple users?

Can an IoT device be treated as a "user agent" posting events **on behalf of** user?

So, all "instances" of an IoT device have same device ID (do not need serial numbers to identify individual device instances). An instance of a device gets associated with a user as part of "on boarding" and gets an access token that uniquely identifies this association.

From that point onwards, all user -- device interactions use the device's access token as reference (or API key).

There will be separate access token for actual "app" (e.g. SmartApp) that will need to be authorized by the user to work with the device that has been associated with the user.

## <a name="architecture"></a>iF IDoT Architecture
![IDoT](https://github.com/Integratingfactor/architecture/blob/master/business/img/SmartThings_IDoT.jpg)

## <a name="idp-project"></a>SmartThings IDP Project
### Project Registration
* project ID : `e2ecd93f-aada-4009-8be1-4fa072c97749`

### Project Applications
* [SmartThings IDoT Service](#idot-service) backend app ID : `b36d560e-8149-42fa-bb41-0d24e1964bb6`
* [SmartThings IDoT Client](#idot-client) client app ID : `7204ae71-c0aa-446a-ae12-460afba58bf4`

### Custom Roles
Define custom roles for device control:

| ROLE | Description |
|------|-------------|
|`OPERATION` | user can onboard, control and view a device |
|`PATIENT` | user can control and view a device |
|`VIEWER`| user can only read device status |

### <a name="invite-users"></a>Invite Users
For the purpose of hackathon, we'll rely on explicit user invitation with fixed roles for demo. In real-world implementation, the owner of a device will "[share](#op-share-device)" the device with friend's identity and specify actions allowed on that "share".

* invite a user with custom role `OPERATION` who can onboard devices
* invite 2 users with custom role `PATIENT` who can control devices
* invite another user with custom role `VIEWER` who can only view status of devices

## <a name="web-service"></a>SmartApp Web Service
TBD

## <a name="idot-service"></a>SmartThings IDoT Service
This is the backend service for interacting with devices on SmartThings IoT Platform...

### <a name="api-onboard-device"></a>API: Onboard SmartThings IoT Device
**POST `/api/v1/devices`** : API to onboard a new device on behalf of a user

**RBAC**:
* authentication requires a valid IDP token
* user should have role `OPERATION` for the project

**Request Schema**:
```
{
  "title": "Device Registration Request Schema",
  "type": "object",
  "properties": {
    "auth_code": {
      "type": "string",
      "description": "auth code for device token request"
    },
    "client_id": {
      "type": "string",
      "description": "client ID for device app"
    },
    "client_secret": {
      "type": "string",
      "description": "client secret for device app"
      },
      "redirect_uri" : {
        "type": "string",
        "description": "redirect URI of the client"        
    }
  }
}
```

**Operation Flow**:
* will generate and issue a device ID
* will store device details, including device access token from SmartThings
* will maintain device access details:
 * device ID
 * account ID of the owner
 * operations list _(all operations for owner)_

**Response Schema**:
```
{
    "title": "Resource Creation Response Schema",
    "type": "object",
    "properties": {
        "id": {
            "type": "string",
            "description" : "UUID of the resource created"
        }
    }
}
```

### <a name="api-share-device"></a>API: Share a SmartThings IoT Device
**PUT `/api/v1/devices/{device_id}/share`** : API to share a device with another user

**RBAC**:
* authentication requires a valid IDP token
* user should have role `OPERATION` for the device

**Request Schema**:
```
{
  TBD
}
```

**Operation Flow**:
* will lookup account ID for provided identity
* will maintain device access details:
 * device ID
 * account ID of shared user
 * operations list _(all operations for owner)_

**Response Schema**: N/A

### <a name="api-status-device"></a>API: Get Status of IoT Device
**GET `/api/v1/devices/{device_id}/status`** : API to get status of a device

**RBAC**:
* authentication requires a valid IDP token
* user should have role `VIEWER` for the device

**Request Schema**: N/A

**Operation Flow**:
* will lookup account ID for provided identity
* will maintain device access details:
 * device ID
 * account ID of shared user
 * operations list _(all operations for owner)_

**Response Schema**:
```
{
  "title": "Device Status Response Schema",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "prop_name": {
        "type": "string",
        "description": "name of property"
      },
      "prop_type": {
        "type": "string",
        "description": "type of property, can be BOOLEAN | NUMBER | RANGE"
      },
      "prop_value": {
        "type": "string",
        "description": "value of the property"
      }
    }
  }
}
```

### <a name="api-control-device"></a>API: Control a SmartThings IoT Device
**PUT `/api/v1/devices/{device_id}/commands`** : API to send a command to a device

**RBAC**:
* authentication requires a valid IDP token
* user should have role `OPERATION` or `PATIENT` for the project
* user should have appropriate role for operation type (e.g. `OWNER` for `on`/`off` and `VIEWER` for `read`)

**Request Schema**:
```
{
  "title": "Device Commands Request Schema",
    "type": "object",
    "properties": {
      "cmd_name": {
        "type": "string",
        "description": "name of command"
      },
      "cmd_type": {
        "type": "string",
        "description": "type of command, can be BOOLEAN | NUMBER | RANGE"
      },
      "cmd_value": {
        "type": "string",
        "description": "value for command"
      }
    }
}
```

**Operation Flow**:
* read up device access details for user account
 * device ID
 * account ID of shared user
 * operations list _(all operations for owner)_
* read up device details from device details
 * device access token
 * device endpoint API

**Response Schema**: N/A

### <a name="api-find-devices"></a>API: Find all devices accessible to user
**GET `/api/v1/devices`** : API to read list of devices accessible to user

**RBAC**:
* authentication requires a valid IDP token
* user should have role `USER` for the project

**Request Schema**: N/A

**Operation Flow**:
TBD

**Response Schema**:
```
{
  "title": "Accessible Devices Response Schema",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "device_id": {
        "type": "string",
        "description": "UUID assigned to device"
      },
      "device_type": {
        "type": "string",
        "description": "type of device"
      },
      "device_name": {
        "type": "string",
        "description": "name of device"
      },
      "device_location": {
        "type": "string",
        "description": "location of the device"
      }
    }
  }
}
```

### <a name="api-read-device"></a>API: Find a device access details to user
**GET `/api/v1/devices/{device_id}`** : API to read details of devices access to user

**RBAC**:
* authentication requires a valid IDP token
* user should have role `USER` for the project

**Request Schema**: N/A

**Operation Flow**:
TBD

**Response Schema**:
```
{
  "title": "Device Details Response Schema",
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "cmd_name": {
        "type": "string",
        "description": "name of command"
      },
      "cmd_type": {
        "type": "string",
        "description": "type of command, can be BOOLEAN | NUMBER | RANGE"
      },
      "min_range": {
        "type": "number",
        "description": "minimum value for input"
      },
      "max_range": {
        "type": "number",
        "description": "minimum value for input"
      }
    }
  }
}
```

## <a name="idot-client"></a>SmartThings IDoT Client
This is the front end client for accessing devices on SmartThings IoT Platform...

### Choice of Platform
| Platform Choices | Pros | Cons |
|------------------|------|------|
| **GitHub pages** | we know how to do this with client side javascript hosted on github pages| fair amount of work to write all the code|
| **Connected SmartApp** | makes it extemely simple to create and distribute as a mobile app| unknown if can handle iF Login flow, unknown if can work with device registration ID provided during onboarding |

### Operations Flow
1. iF Login user
1. <a name="op-onboard-device"></a>choice: onboard device
 2. prompt user for SmartThings Web Service client ID / secret
 2. start [SmartThings oAuth flow](http://docs.smartthings.com/en/latest/smartapp-web-services-developers-guide/authorization.html) and obtain access token (**Example:** `https://graph.api.smartthings.com/oauth/confirm_access?client_secret=38ecf2ca-e14b-444c-8ade-3ace158fc008&response_type=code&scope=app&redirect_uri=http%3A%2F%2Flocalhost%3A8080&client_id=a371b405-9e65-4158-a3a3-46c475cd3918`)
 2. create [new device registration](#api-onboard-device) with backend service
 2. back to choice  
1. <a name="op-read-device"></a>choice: view device status
 2. get [existing device list](#api-find-devices) from backend
 2. select a device from list
 2. get [device status](#api-read-device) from backend and display
 2. back to choice
1. <a name="op-control-device"></a>choice: control device
 2. get [existing device list](#api-find-devices) from backend
 2. select a device from list
 2. send a [command for device](#api-control-device) to backend
 2. back to choice
1. ~~<a name="op-share-device"></a>choice: share device~~ _(for demo we'll rely on [user invitations](#invite-users) with explicit role assignments)_
 2. get [existing device list](#api-find-devices) from backend
 2. select a device from list
 2. send a [share request with another user identity](#api-share-device) for device to backend
 2. back to choice

## Obsolete Notes
* BYOId framework
 * use IDP service for BOYId
 * **Q:** _Should the user's SmartThings identity be one of the aggregated identity at IDP?_
* IoT device registration framework
 * device needs to be registered with IDP to get an IDP client ID needed during device onboarding token grant
 * ~~for SmartThings Web Service based devices, will also need to initiate an OAuth authorization from SmartThings Platform using registered Web Services client ID~~
 * for SmartThings Web Service based devices, will need to also save SmartThings Web Service SmartApp Client ID/Secret that will be needed for SmartThing token request during device onbaording
 * **Q:** _Can a single Smarthing Web Service client ID be shared among all/any users?_
* IoT device onboarding framework
 * device onboarding requires a token grant from the user to the device and a callback url registration (e.g. google cloud messaging, or webhook, or an API endpoint etc.)
 * for SmartThings based devices, onboarding flow would be as following:
  1. user logs on to IDoT Service
  1. once user is logged into IDoT service, user selects option to onboard a SmartThings device
  1. IDoT Service redirects user to SmartThings login page with _(known/preconfigured)_ Web Service Client ID
  1. user authenticates with SmartThings and authorizes IDoT with device access token grant
  1. IDoT saves access token grant for SmartThings device from the user using their account ID ~~and _(known/preconfigured)_ device's WebService API endpoint url~~
  1. IDoT service uses SmartThings access token to redirect user to SmartThings Web Service's _(known/preconfigured)_ onboarding endpoint that will initiate IDP token grant request for device onboarding
  1. User authenticates with IDP and grants access token to SmartThing Web Service for the device being onboarded
  1. SmartThings Web Service registers the device with IDoT using IDP access token and service's call back url
  1. from this point on IDoT and Web Services are both mutually authenticated and authorized by the user
 * IDoT service will maintain the user and onbaorded device's call back url registration
* RBAC and device access management framework
 * device manager needs to perform following RBAC checks for user operation commands:
   * request must have a valid IDP issued access token
   * for individual access device (only 1 user -- 1 device access) token owner's account ID must match the account ID of device onboarding token user's account ID  
     **Q:** _Can SmartThings Web Service SmartApp maintain different session/runtime token values?_
   * for group access (family members -- 1 device access), token owner's ROLE must match the ROLE in device onboarding token (will need to ensure that device onboarding token only has 1 ROLE, to match family's ID)
   * to ensure that its not a re-purposed token from some other project, operation command's token's project ID must match the project ID of the device onboarding token
   * for different previlige operations (baby sitter can only mute, but not shutdown) need to verify that command's token has necessary scope required for the operation of the device  
**TK:** _This will require IDoT supporting a temp user authorization from device owner to another user_.

> So for SmartThings Web Service based devices, only OAuth access token that can used in Authorization is the actual SmartThings granted token. So for this simulated case will need to package the user's token into API call to WebService as a request parameter. This also means it does not makes any sense to initiate IDP authentication from the Web Service SmartApp. Actually IDoT service should be the one getting token access from user (at least for this simulated scenario), and then do the token validation for user operation requests from user at IDoT itself. Any access to Web Service is already protected with the SmartThings granted token.
