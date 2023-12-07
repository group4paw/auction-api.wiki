Painting API allows you to manage painting-related functionalities such as creating a painting, retrieving paintings by ID or user ID, updating painting description, updating painting details, deleting a painting, and getting painting details by ID.

## Endpoints

- `POST /painting/create`
- `PUT /painting/:id/update-desc`
- `GET /painting/:id`
- `GET /painting/user/:userId`
- `DELETE /painting/:id`
- `PUT /painting/:id`

## Create Painting

### Request

```http
POST /painting/create
```

### Parameters

| Parameter            | Type    | Description                |
|----------------------|---------|----------------------------|
| `title`              | string  | Title of the painting       |
| `description`        | string  | Description of the painting |
| `medium`             | string  | Painting medium             |
| `width`              | number  | Painting width              |
| `height`             | number  | Painting height             |
| `frame`              | string  | Type of frame               |
| `cityFrom`           | string  | City of origin              |
| `weight`             | number  | Painting weight             |
| `sellerId`           | string  | ID of the seller            |
| `estimatedDelivery`  | string  | Estimated delivery date    |
| `image`              | string  | Image URL of the painting   |

### Response

```json
{
  "success": true,
  "data":   {
    "_id": "d741b5deb4f526901732891e",
    "title": "Lorem Ipsum",
    "description": "Lorem Ipsum dolor sit amet.",
    "medium": "Canvas",
    "width": 0,
    "height": 0,
    "frame": "Wooden",
    "cityFrom": "Anytown",
    "weight": 0,
    "image": "image.jpg",,
    "createdAt": "2023-01-01T00:00:00.000Z",
    "updatedAt": "2023-01-01T00:00:00.000Z",
    "__v": 0
  },
  "message": "Painting data created successfully"
}
```

## Update Painting Description

### Request

```http
PUT /painting/:id/update-desc
```

### Parameters

| Parameter | Type   | Description                   |
|-----------|--------|-------------------------------|
| `id`      | string | Painting's ID                 |
| `newDesc` | string | New description for painting  |

### Response

```json
{
  "message": "Painting description updated successfully",
  "newDesc": "New painting description"
}
```

## Get Painting by ID

### Request

```http
GET /painting/:id
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `id`      | string | Painting's ID       |

### Response

```json
{
  "painting": {
    "_id": "d741b5deb4f526901732891e",
    "title": "Lorem Ipsum",
    "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
    "medium": "Canvas",
    "width": 0,
    "height": 0,
    "frame": "Wooden",
    "cityFrom": "Anytown",
    "weight": 0,
    "image": "image.jpg",
    "sellerId": {
      "_id": "d741b5deb4f526901732891e",
      "name": "John Doe",
      "username": "johndoe",
      "email": "johndoe@gmail.com",
      "password": "$2b$10$D/hDsN1.l2V1VMXz8T03LO2DZrPuh7/JidTTUGIZstr7F.shDiPb2",
      "phoneNumber": 1234567890,
      "balance": 0,
      "address": "Anytown",
      "createdAt": "2023-01-01T00:00:00.000Z",
      "updatedAt": "2023-01-01T00:00:00.000Z",
      "__v": 0,
      "image": "image.jpg"
    },
    "createdAt": "2023-01-01T00:00:00.000Z",
    "updatedAt": "2023-01-01T00:00:00.000Z",
    "__v": 0
  },
  "message": "painting data retrieved successfully"
}

```

## Get Paintings by User ID

### Request

```http
GET /painting/user/:userId
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `userId`  | string | Seller's ID        |

### Response

```json
{
  "paintings": [
    {
      "_id": "d741b5deb4f526901732891e",
      "title": "Lorem Ipsum",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "medium": "Canvas",
      "width": 0,
      "height": 0,
      "frame": "Wooden",
      "cityFrom": "Anytown",
      "weight": 0,
      "image": "image.jpg",
      "sellerId": "d741b5deb4f526901732891e",
      "createdAt": "2023-01-01T00:00:00.000Z",
      "updatedAt": "2023-01-01T00:00:00.000Z",
      "__v": 0
    }
  ],
  "message": "Paintings data retrieved successfully"
}
```

## Update Painting

### Request

```http
PUT /painting/:id
```

### Parameters

| Parameter            | Type    | Description                |
|----------------------|---------|----------------------------|
| `title`              | string  | Updated title of the painting       |
| `description`        | string  | Updated description of the painting |
| `medium`             | string  | Updated painting medium             |
| `width`              | number  | Updated painting width              |
| `height`             | number  | Updated painting height             |
| `frame`              | string  | Updated type of frame               |
| `cityFrom`           | string  | Updated city of origin              |
| `weight`             | number  | Updated painting weight             |
| `estimatedDelivery`  | string  | Updated estimated delivery date    |

### Response

```json
{
  "message": "Painting data updated successfully",
  "painting": {
      "_id": "d741b5deb4f526901732891e",
      "title": "Lorem Ipsum",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit.",
      "medium": "Canvas",
      "width": 0,
      "height": 0,
      "frame": "Wooden",
      "cityFrom": "Anytown",
      "weight": 0,
      "image": "image.jpg",
      "sellerId": "d741b5deb4f526901732891e",
      "createdAt": "2023-01-01T00:00:00.000Z",
      "updatedAt": "2023-01-01T00:00:00.000Z",
      "__v": 0
    }
}
```

## Delete Painting

### Request

```http
DELETE /painting/:id
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `id`      | string | Painting's ID       |

### Response

```json
{
  "message": "Painting deleted successfully"
}
```