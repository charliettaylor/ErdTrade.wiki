# AuthModule

The `AuthModule` handles all of the authorization protocols and processes for the API. The following endpoints are particularly important:
* /auth/register
* /auth/login
* /auth/authenticate

These endpoints are rather self-explanatory and are self-documented within the codebase, so please feel free to look over at them if you're concerned about how they operate. 

## Encryption Service

The `AuthModule` exposes a utility service for the hashing, salting, and comparison of hashed/plaintext values. This can be easily implemented by simply importing the `AuthModule` into whatever module you are creating – through this importation, you will gain access to the encryption service.


TBC