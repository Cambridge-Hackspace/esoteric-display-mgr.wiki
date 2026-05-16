# Esoteric Display Manager API Documentation

## Overview

The Esoteric Display Manager provides a JSON REST API for managing displays, media, and multiplexed UDP streams.

* **Base URL:** `/api`
* **Content-Type:** All requests and responses should use `application/json`.
* **Authentication:** All endpoints require an `x-api-key` HTTP header.

### Authentication & Authorization
Include your API key in the headers of every request:
```http
x-api-key: YOUR_API_KEY
```

If the key is missing or invalid, the API will return a `401 Unauthorized` response.
Additionally, actions are protected by Role-Based Access Control (RBAC). If your user account does not possess the required permission for an endpo\
int, the API will return a `403 Forbidden` response.

---

## Streams API

Endpoints to manage dynamically allocated UDP streams that target specific hardware displays.

### List Available Displays
Retrieves a list of all hardware displays the current user is authorized to view.

* **Endpoint:** `GET /api/displays`
* **Required Permission:** `displays:list` or `displays:manage`

**Response (`200 OK`)**
```json
{
  "data": [
    {
      "id": 1,
      "label": "Front Window Display",
      "ip_address": "192.168.1.50",
      "port": 8080
    }
  ]
}
```

### Open a UDP Stream
Allocates a new UDP stream port that multiplexes traffic to a specific subset of displays.

* **Endpoint:** `POST /api/streams`
* **Required Permission:** `stream:connect`

**Request Body**
```json
{
  "display_ids": [1, 2, 5]
}
```

**Responses**
* `200 OK` - Successfully allocated a port.
  ```json
  {
    "success": true,
    "port": 12345,
    "message": "UDP stream opened"
  }
  ```
* `500 Internal Server Error` - The system failed to allocate a UDP port.
  ```json
  {
    "error": "Failed to allocate UDP port"
  }
  ```

### Close a UDP Stream
Closes an active UDP stream by its allocated port. Note: Users can only close streams that they originally opened.

* **Endpoint:** `DELETE /api/streams/:port`
* **Required Permission:** `stream:connect`

**URL Parameters**
* `port` (Integer) - The UDP port number returned when the stream was created.

**Responses**
* `200 OK` - Stream successfully closed.
  ```json
  {
    "success": true,
    "message": "UDP stream closed"
  }
  ```
* `403 Forbidden` - You do not own this stream.
  ```json
  {
    "error": "You do not have permission to close a stream you did not open."
  }
  ```
* `404 Not Found` - Stream does not exist.
  ```json
  {
    "error": "Stream not found (or it was already closed)."
  }
  ```

---

## Media API

Endpoints for managing media items stored in the display manager.

### List Media Items
Retrieves all registered media items in the system.

* **Endpoint:** `GET /api/media`
* **Required Permission:** `media:manage`

**Response (`200 OK`)**
```json
{
  "data": [
    {
      "id": 10,
      "media_type": "image",
      "content": "logo.png",
      "marquee": false,
      "sizing": "fit",
      "protected": true
    }
  ]
}
```

### Create Media Item
Uploads or registers a new media item.

* **Endpoint:** `POST /api/media`
* **Required Permission:** `media:manage`

**Request Body**
*(Standard parameters matching your Ecto schema's changeset expectations, e.g.:)*
```json
{
  "media_type": "text",
  "content": "Welcome to the show!",
  "marquee": true,
  "sizing": "fill"
}
```

**Responses**
* `200 OK` - Successfully created.
  ```json
  {
    "success": true,
    "item": {
      "id": 11,
      "content": "Welcome to the show!"
    }
  }
  ```
* `422 Unprocessable Entity` - Payload failed validation.
  ```json
  {
    "error": "Invalid parameters"
  }
  ```

### Delete Media Item
Permanently deletes a media item by its ID.

* **Endpoint:** `DELETE /api/media/:id`
* **Required Permission:** `media:manage`

**URL Parameters**
* `id` (Integer) - The ID of the media item to delete.

**Responses**
* `200 OK` - Item successfully deleted.
  ```json
  {
    "success": true,
    "message": "Deleted"
  }
  ```
* `403 Forbidden` - The system prevents the deletion of this specific item.
  ```json
  {
    "error": "Cannot delete protected media."
  }
  ```

###