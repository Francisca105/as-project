# Architectural Constraints

## C-1: File Size Limit
* Files must be 10 GB or smaller.
* The system must enforce this limit for all uploads.

## C-2: Data Encryption
* Files in the storage must be encrypted.
* Encryption is a mandatory requirement for data at rest.

## C-3: Supported Platforms
* The application must support both Web and Mobile interfaces.
* The backend must provide APIs compatible with both platforms.

## C-4: Consistency Model
* The system requires strong consistency by default.
* It is unacceptable for a file to be shown differently by different clients at the same time.

## C-5: Communication Security
* All APIs require user authentication.
* Data transfer between the client and backend servers must be protected using HTTPS (SSL).

## C-6: Reliability
* Data loss is unacceptable.
* The system must guarantee the durability of stored files.
