Insurance API allows you to manage insurance-related functionalities such as creating insurance, retrieving all insurances, and getting insurance details by ID.

## Endpoints

- `POST /insurance`
- `GET /insurance/:id`
- `GET /insurance`

## Create Insurance

### Request

```http
POST /insurance
```

### Parameters

| Parameter | Type   | Description              |
|-----------|--------|--------------------------|
| `name`    | string | Name of the insurance     |
| `price`   | number | Price of the insurance    |

### Response

```json
{
  "success": true,
  "data": {
    "_id": "d741b5deb4f526901732891e",
    "name": "John Doe",
    "price": 500,
    "createdAt": "2023-01-01T00:00:00.000Z",
    "updatedAt": "2023-01-01T00:00:00.000Z",
    "__v": 0
  },
  "message": "Insurance created successfully"
}
```

## Get All Insurances

### Request

```http
GET /insurance
```

### Response

```json
{
  "insurance": [
    {
      "_id": "d741b5deb4f526901732891e",
      "name": "John Doe",
      "price": 500,
      "createdAt": "2023-01-01T00:00:00.000Z",
      "updatedAt": "2023-01-01T00:00:00.000Z",
      "__v": 0
    }
  ]
}
```

## Get Insurance by ID

### Request

```http
GET /insurance/:id
```

### Parameters

| Parameter    | Type   | Description        |
|--------------|--------|--------------------|
| `id`         | string | Insurance's ID      |

### Response

```json
{
  "insurance": {
    "_id": "d741b5deb4f526901732891e",
    "name": "John Doe",
    "price": 500,
    "createdAt": "2023-01-01T00:00:00.000Z",
    "updatedAt": "2023-01-01T00:00:00.000Z",
    "__v": 0
  }
}
```