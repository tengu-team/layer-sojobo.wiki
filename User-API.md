> [Wiki](Home) ▸ **User API**

The User-API provides user management over all controllers.

**Currently, all the calls must be made with BasicAuth in the request!**

## API Calls
- [/tengu/login](#login)
- [/users](#users)
- [/users/[user]](#user)
- [/users/[user]/ssh](#ssh)
- [/users/[user]/credentials](#credentials)
- [/users/[user]/credentials/[credential]](#credential)
- [/users/[user]/controllers](#controllers)
- [/users/[user]/controllers/[controller]](#controller)
- [/users/[user]/controllers/[controller]/models](#models)
- [/users/[user]/controllers/[controller]/models/[model]](#model)

## **/tengu/login** <a name="login"></a>
#### **Request Type**: POST
* **Description**:
  Verifies the provided BasicAuth.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**

* **Successful response**:
  - code: 200
  - message:
  ```json
  "Success"
  ```

## **/users** <a name="users"></a>
#### **Request type**: GET
* **Description**:
  Returns all of the information of all the users (with all their controller access and model access)
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  Remark: credentials are cloud-type specific: the actual value of the key-attribute depends on the type.
  ```json
  [
    {
      "name": "admin",
      "active": true,
      "credentials": [
        {
          "name": "admin",
          "type": "jsonfile",
          "key": {
            "file": "google_cred_file"
          }
        }
      ],
      "ssh_keys": [],
      "controllers": [
        {
          "name": "gce1",
          "type": "google",
          "access": "superuser",
          "models": [
            {
              "name": "default",
              "access": "admin"
            }
          ]
        }
      ]
    }
  ]
  ```

#### **Request type**: POST
* **Description**:
  Creates a new user. Checks if the user exists.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:
  - username
  - password
```json
{"username" : "tengu", "password":"Tengu123"}
```
* **Successful response**:
  - code: 202
  - message:
  ```json
  "User <username> is being created."
  ```

## **/users/[user]** <a name="user"></a>
#### **Request type**: GET
* **Description**:
  Gets the info of a user. Checks if the user exists.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  Remark: credentials are cloud-type specific: the actual value of the key-attribute depends on the type.
  ```json
  {
    "name": "admin",
    "active": true,
    "credentials": [
      {
        "name": "admin",
        "type": "google",
        "type": "jsonfile",
        "key": {
          "file": "google_cred_file"
        }
      }
    ],
    "ssh_keys": [],
    "controllers": [
      {
        "name": "gce1",
        "access": "superuser",
        "models": [
          {
            "name": "default",
            "access": "admin"
          }
        ]
      }
    ]
  }
  ```

#### **Request type**: PUT
* **Description**:
  Changes the user password.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:
  - password
```json
{"password": "new_password"}
```
* **Successful response**:
  - code: 200
  - message:
  ```json
  "succesfully changed password for user admin"
  ```

#### **Request type**: DELETE
* **Description**:
  Removes the user.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 202
  - message:
```json
"User <username> is being removed"
```

## **/users/[user]/ssh-keys** <a name="ssh"></a>
#### **Request type**: GET
* **Description**:
  Gets the SSH-keys of a user.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
```json
[
"ssh-rsa.......XBxibNIO9VTowqG0dsgsBLrJs7MhkMk0h/......+oV1m1GXqhAkai/qrfRGLmGUUre......QUnNCv7V2FeWh3IC/atyB0SBD tengu@tengu-PC"
]
```

#### **Request type**: PUT
* **Description**:
  Adds an SSH-key for a user.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:
  - list of ssh-keys that will have to be available for the user(including existing ones).
```json
{"ssh-keys": ["ssh-rsa.......XBxibNIO9VTowqG0dsgsBLrJs7MhkMk0h/......+oV1m1GXqhAkai/qrfRGLmGUUre......QUnNCv7V2FeWh3IC/atyB0SBD tengu@tengu-PC"]}
```
* **Successful response**:
  - code: 202
  - message:
  ```json
  "Process being handeled"
  ```

## **/users/[user]/credentials** <a name="credentials"></a>
#### **Request type**: GET
* **Description**:
  Gets the credentials of a user.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:

```json
[
    {"name" : "mijn_credentials",
     "type": "google",
     "credential": {
            "type": "service_account",
            "project_id": "<Project-id>",
            "private_key_id": "<private_key_id>",
            "private_key": "<private_key>",
            "client_email": "<client_email>",
            "client_id": "<client_id>",
            "auth_uri": "https://accounts.google.com/o/oauth2/auth",
            "token_uri": "https://accounts.google.com/o/oauth2/token",
            "auth_provider_x509_cert_url": "<auth_provider_x509_cert_url>",
            "client_x509_cert_url": "<client_x509_cert_url>"}
        } 
}
]
```

#### **Request type**: POST
* **Description**:
  Adds an credential for a user.
* **Required headers**:
  - api-key
  - Content-Type:application/json
```json
{
    "name" : "mijn_credentials",
    "type": "google",
    "credential": {
            "type": "service_account",
            "project_id": "<Project-id>",
            "private_key_id": "<private_key_id>",
            "private_key": "<private_key>",
            "client_email": "<client_email>",
            "client_id": "<client_id>",
            "auth_uri": "https://accounts.google.com/o/oauth2/auth",
            "token_uri": "https://accounts.google.com/o/oauth2/token",
            "auth_provider_x509_cert_url": "<auth_provider_x509_cert_url>",
            "client_x509_cert_url": "<client_x509_cert_url>"}
        } 
}
```

* **Successful response**:
  - code: 200
  - message:

```json
[
    {"name" : "mijn_credentials",
     "type": "google",
     "credential": {
            "type": "service_account",
            "project_id": "<Project-id>",
            "private_key_id": "<private_key_id>",
            "private_key": "<private_key>",
            "client_email": "<client_email>",
            "client_id": "<client_id>",
            "auth_uri": "https://accounts.google.com/o/oauth2/auth",
            "token_uri": "https://accounts.google.com/o/oauth2/token",
            "auth_provider_x509_cert_url": "<auth_provider_x509_cert_url>",
            "client_x509_cert_url": "<client_x509_cert_url>"}
        } 
}
]
```

## **/users/[user]/credentials/[credential]** <a name="credential"></a>
#### **Request type**: GET
* **Description**:
  Gets a specific credential of a user.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  ```json
```json
{
    "name" : "mijn_credentials",
    "type": "google",
    "credential": {
            "type": "service_account",
            "project_id": "<Project-id>",
            "private_key_id": "<private_key_id>",
            "private_key": "<private_key>",
            "client_email": "<client_email>",
            "client_id": "<client_id>",
            "auth_uri": "https://accounts.google.com/o/oauth2/auth",
            "token_uri": "https://accounts.google.com/o/oauth2/token",
            "auth_provider_x509_cert_url": "<auth_provider_x509_cert_url>",
            "client_x509_cert_url": "<client_x509_cert_url>"}
        } 
}

  ```


#### **Request type**: DELETE
* **Description**:
  Removes the users credential.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  ```json
[
    {"name" : "mijn_credentials",
     "type": "google",
     "credential": {
            "type": "service_account",
            "project_id": "<Project-id>",
            "private_key_id": "<private_key_id>",
            "private_key": "<private_key>",
            "client_email": "<client_email>",
            "client_id": "<client_id>",
            "auth_uri": "https://accounts.google.com/o/oauth2/auth",
            "token_uri": "https://accounts.google.com/o/oauth2/token",
            "auth_provider_x509_cert_url": "<auth_provider_x509_cert_url>",
            "client_x509_cert_url": "<client_x509_cert_url>"}
        } 
}
]
  ```

## **/users/[user]/controllers** <a name="controllers"></a>
#### **Request type**: GET
* **Description**:
  Gives all the controllers the user has access to, with the access level
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  ```json
 [
    {
        "access": "login",
        "name": "tengutrial",
        "models": [],
        "type": "google"
    }
]

  ```

## **/users/[user]/controllers/[controller]** <a name="controller"></a>
#### **Request type**: GET
* **Description**:
  Gives the users access to this controller and it's models it has access to
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  ```json
  {
      "controller_name": {
          "access": "superuser",
          "models": [
              {
                  "controller": "admin"
              },
              {
                  "default": "admin"
              }
          ],
          "type": "google"
      }
  }
  ```

#### **Request type**: PUT
* **Description**:
  Gives a user the given access to a controller
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:
  - access = {login | add-model | superuser}
```
{"access" : "access_level"}
```
* **Successful response**:
  - code: 202
  - message:
  ```json
  "The user's access is being changed"
  ```

## **/users/[user]/controllers/[controller]/models** <a name="models"></a>
#### **Request type**: GET
* **Description**:
  Shows the models a user has access to with his access level
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  ```json
  [
    {
      "name": "model-name",
      "access": "model access"
    }
  ]
  ```

#### **Request type**: PUT
* **Description**:
    Set the access levels for a user for the given models.
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:
  - list with dicts:
       - acces_levels = {read | write | admin}
```json
  [{"name" : "modelname", "access" : "read"}]
```
* **Successful response**:
  - code: 202
  - message:
  ```json
 "The model access is being changed"
  ```

## **/users/[user]/controllers/[controller]/models/[model]** <a name="model"></a>
#### **Request type**: GET
* **Description**:
  Gets the access of the user to the model
* **Required headers**:
  - api-key
  - Content-Type:application/json
* **Required body**:

* **Successful response**:
  - code: 200
  - message:
  ```json
  {
    "name": "model-name",
    "access": "model access"
  }
  ```
