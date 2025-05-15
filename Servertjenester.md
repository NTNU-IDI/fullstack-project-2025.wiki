# API Endepunkter

## Storage Controller
  - `PUT /api/storages/update`  
    *Update storage name and location*
  - `POST /api/storages/remove-member`  
    *Remove user from storage*
  - `POST /api/storages/join`  
    *Join a storage*
  - `POST /api/storages/create`  
    *Create new storage*
  - `GET /api/storages/{id}/members`  
    *Get member names of a storage*
  - `GET /api/storages/my-storages`  
    *Get all storages a user is connected to*
  - `DELETE /api/storages/{id}`  
    *Delete a storage by ID*


## Item Controller
  - `POST /api/items/item-instances/{itemInstanceId}/edit`  
    *Edit an already existing item instance*
  - `POST /api/items/create-item-instance`  
    *Create Item Instance*
  - `GET /api/items`  
    *Get all items*
  - `GET /api/items/storage/{storageId}/item-instances`  
    *Get readable item list for a storage*
  - `DELETE /api/items/item-instances`  
    *Delete one or multiple item instances*

## User Controller
- `PUT /api/user/edit/password`  
  *Change current user's password*
- `PUT /api/user/edit/name-email`  
  *Edit current user's name and email*
- `POST /api/user/privacy-policy/delete-location-history`  
  *Delete location history*
- `POST /api/user/privacy-policy/change-location-tracking`  
  *Set location tracking preference*


## Scenario Controller
- `POST /api/scenarios/update`  
  *Update Scenario*
- `POST /api/scenarios/create`  
  *Create Scenario*
- `GET /api/scenarios/getAll`  
  *Get All Scenarios*
- `GET /api/scenarios/get/{id}`  
  *Get Scenario by ID*
- `DELETE /api/scenarios/delete/{id}`  
  *Delete Scenario*

## Marker Controller
- `POST /api/markers/update`  
  *Updates markers*
- `POST /api/markers/create`  
  *Creates markers*
- `POST /api/markers/closest`  
  *Finds the closest marker by type and location*
- `GET /api/markers/getAll`  
  *Get all markers*
- `GET /api/markers/get/{id}`  
  *Get marker by id*
- `DELETE /api/markers/delete/{id}`  
  *Deletes markers*

## Location Controller
- `POST /api/location/update`  
  *Update coordinates of a user*
- `GET /api/location/{userId}`  
  *Get coordinates of a user*

## Event Controller
- `POST /api/events/update`  
  *Update event*
- `POST /api/events/create`  
  *Create new event*
- `GET /api/events/get/{id}`  
  *Get event by ID*
- `GET /api/events/all`  
  *Get all events*
- `DELETE /api/events/delete/{id}`  
  *Delete event by ID*

## Checkpoint Controller
- `POST /api/checkpoints/assign`  
  *Assign checkpoints to user*
- `GET /api/checkpoints`  
  *Get all checkpoints*
- `GET /api/checkpoints/my-checkpoints`  
  *Get user's checkpoints with progress*

## Auth Controller
- `POST /api/auth/signup`  
  *User signup*
- `POST /api/auth/login`  
  *User login*
- `GET /api/auth/email-verification/{verificationCode}`  
  *Verify user*

## Notification Controller
- `Endpoint: ws://localhost:8080/ws/topic/public/newsAlerts`  
   *receives notification alerts in real time*
- `Endpoint: ws://localhost:8080/ws/topic/public/events`  
   *receives event news in real time*
