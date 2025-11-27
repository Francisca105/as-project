# System Context

## Diagram

```mermaid
graph TD
    subgraph "Cloud Storage System"
        System[Cloud Storage & Sync Platform]
    end

    subgraph "External Actors"
        User[End User]
        Device[User Device]
        Collaborator[Collaborator]
        NotificationService[Notification Delivery Service]
        CloudStorage[Cloud Storage Provider]
    end

    User --> Device
    Device --> System
    System --> CloudStorage
    System --> NotificationService
    Collaborator --> System
```

## External Actors

| Actor                             | Description                                                                                                  |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **End User**                      | Primary actor who uploads, downloads, manages versions, shares files, and receives notifications.            |
| **User Device**                   | Represents desktop, mobile, or web clients that interact with the system to sync, upload, or download files. |
| **Collaborator**                  | External user receiving shared files and interacting through view or edit permissions.                       |
| **Notification Delivery Service** | External push/long-polling distribution service responsible for delivering sync and sharing notifications.   |
| **Cloud Storage Provider**        | External storage system responsible for storing, retrieving, and replicating file blocks securely.           |
