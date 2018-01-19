You can configure Quickpaste through the [appsettings.json](https://github.com/Beyhum/Quickpaste/blob/master/Quickpaste/appsettings.json) file in the application's root directory.   
The appsettings.json file represents a JSON object with multiple sections handling different settings of the application. During runtime, the file is parsed and turned into a Configuration object that can be used throughout the application.  

### Environment-specific settings
You can also add an optional appsettings.{environment}.json file where {environment} is the environment in which the application is running (e.g. `appsettings.Production.json` - first letter is Uppercase). Any attribute in the appsettings.{environment}.json will override existing settings specified in the appsettings.json file.

### Configuration Sections
[Hosting](#hosting)  
[BlobStorage](#blobstorage)  
[Auth](#auth)  
[Database](#database)  
[User](#user)  

## Hosting
### Hostname
#### (Default: `http://localhost:44340/`)
The base url of your Quickpaste web app. Defaults to `http://localhost:44340`. If you own a domain, make sure to set this to `http://yourdomain.com`. If you've setup SSL, consider changing `http` to `https`.
### ReverseProxyHost
#### (Default: `http://localhost:5000`)
The host on which Quickpaste will listen for requests forwarded by the reverse proxy. Make sure that your reverse proxy forwards requests to this value.
### RequireSSL
#### (Default: `false`)
If set to `true`, Quickpaste will redirect all HTTP requests to HTTPS (requires a valid SSL certificate). If your reverse proxy is in charge of redirecting to HTTPS, keep this value as `false`.

## BlobStorage
### Provider
#### (Default: `Local`)
Determines how should paste blobs (files) be stored. Currently available options are `Local` (stored in SQLite DB on Quickpaste server) and `Azure` (stored on Azure Blob Storage account).  
You can add your own blob storage provider by implementing the [IBlobStorageStrategy](https://github.com/Beyhum/quickpaste/blob/master/Quickpaste/Services/BlobServices/IBlobStorageStrategy.cs) interface and registering it in the [BlobServiceSetup AddStorageService() method](https://github.com/Beyhum/quickpaste/blob/master/Quickpaste/StartupSetup/BlobServiceSetup.cs)
### MaxFileBytes
#### (Default: `100000000`)
The maximum accepted size of a blob in bytes. If running Quickpaste behind a reverse proxy, make sure to change the maximum request size as well.
### Local:ConnectionString
#### (Default: `Filename=Quickpasteblob.db`) - Only required for `Local` Provider
The SQLite connection string to use for storing blobs locally.
### Azure:Account
#### (Default: `null`) - Only required for `Azure` Provider
The Azure Storage Account name.
### Azure:Key
#### (Default: `null`) - Only required for `Azure` Provider
The Azure Storage Account key.
### Azure:PublicContainerName and Azure:PrivateContainerName  
#### (Defaults: `public` and `private`) - Only required for `Azure` Provider
The names of the public and private containers.

## Auth
### Duration
#### (Default: `360000`)
The duration in minutes of an Authentication Token (JWT) before it expires.
### Key
#### (Default: `null`) - Generated at Runtime if null
The key used to sign an Authentication Token. If this value is set to null when Quickpaste is run, an Auth Section with the Key attribute will be added to the appsettings.{currentEnvironment}.json file (the Key's value will be a random HMACSHA256 key encoded as a base 64 string).

## Database
### ConnectionString
#### (Default: `Filename=Quickpaste.db`)
The SQLite connection string for the main Quickpaste database (stores Pastes, Users, Upload Links)

## User
### DefaultUsername and DefaultPasscode
#### (Defaults: `quickpaste` and `quickpaste`)
The credentials to use when creating the first User for your Quickpaste server. The default username/passcode are **only used** for creating the **actual** username/password to login to your server as a user and manage pastes.  
There can only be 1 User per Quickpaste server. The `DefaultUsername` and `DefaultPasscode` have **no purpose** after creating the first user.

