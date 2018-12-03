# OpenNav Documentation

## Groups
* [Classes and Structs](https://github.com/SylvanM/OpenNav/wiki/Classes-and-Structs)
* [Helper Files](https://github.com/SylvanM/OpenNav/wiki/Helper-Files)
* [RSA](https://github.com/SylvanM/OpenNav/wiki/RSA)
* [View Controllers](https://github.com/SylvanM/OpenNav/wiki/View-Controllers)

## Overview

### Basic Operation

OpenNav uses 000webhost.com to host its servers, and all files can be found [here](navdataservice.000webhostapp.com), though the files are encrypted so you won't have much luck reading them. 

There is a database that contains user information, so that data can be securely transferred to the device using RSA. Every device has have an app ID and a pair of RSA keys generated on first launch. The app ID and public key are uploaded to the database so the server can send encrypted information to the device.

### Crypto

OpenNav uses [krzyzanowskim's](https://github.com/krzyzanowskim) [CryptoSwift](https://github.com/krzyzanowskim/CryptoSwift) and uses AES-CBC to encrypt and decrypt the layouts on the webservice. We are working to change this to AES-GCM for improved security