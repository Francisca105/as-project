# System Context

## Diagram

```mermaid
graph TD
    subgraph "Case Study System"
        System[Google Drive System]
    end

    subgraph "External Actors"
        User[Registered User]
        CloudStorage[Cloud Storage Provider]
    end

    User -- "Uploads, downloads, syncs, and shares files" --> System
    System -- "Persists encrypted file blocks and cold data" --> CloudStorage
```

## External Actor


|Actor|Description|
|---|---|
|Registered User|The primary human actor who interacts with the system via mobile or web applications. They perform actions such as uploading files, organizing directories, downloading content, and sharing files with other users. They expect strong consistency and cross-device synchronization.|
|Cloud Storage Provider|An external infrastructure service (e.g., Amazon S3, Amazon Glacier) responsible for the physical storage of encrypted file blocks. The system delegates the durability, high availability, and scalability of the raw data storage to this provider, while managing metadata and encryption keys internally.|
