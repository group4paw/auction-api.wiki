Customer API allows you to manage customer-related functionalities such as sign-up, sign-in, retrieve customer information, and update customer balance.

## Endpoints

- `POST /customer/signup`
- `POST /customer/signin`
- `GET /customer/:id`
- `PUT /customer/:id/update-balance`
- `GET /customer/info/:id`

## Customer Sign-Up

### Request

```http
POST /customer/signup 
```

### Parameters

| Parameter      | Type   | Description                    |
|----------------|--------|--------------------------------|
| `name`         | string | Customer's name                |
| `username`     | string | Customer's username            |
| `email`        | string | Customer's email               |
| `password`     | string | Customer's password            |
| `phoneNumber`  | string | Customer's phone number        |
| `address`      | string | Customer's address             |
| `image`        | string | URL to the customer's image     |

### Response

```json
{
  "success": true,
  "data": {
    "_id": "d741b5deb4f526901732891e",
    "name": "John Doe",
    "username": "johndoe",
    "email": "john.doe@example.com",
    "password": "$2b$10$8ti4DoJYzi4dR1G/fxNAvHi2t6Tq0EqaWQ90TMzS/Lneye27qa1zm",
    "phoneNumber": 123456789,
    "balance": 0,
    "address": "Somewhere",
    "image": "image.jpg",
    "createdAt": "2023-01-01T00:00:00.000Z",
    "updatedAt": "2023-01-01T00:00:00.000Z",
    "__v": 0
  },
  "message": "Customer created successfully"
}
```

## Customer Sign-In

### Request

```http
POST /customer/signin
```

### Parameters

| Parameter | Type   | Description         |
|-----------|--------|---------------------|
| `email`   | string | Customer's email    |
| `password`| string | Customer's password |

### Response

```json
{
    "message": "Sign-in successful",
    "customer": {
        "_id": "d741b5deb4f526901732891e",
        "name": "John Doe",
        "username": "johndoe",
        "email": "john.doe@example.com",
        "phoneNumber": 123456789,
        "balance": 0,
        "address": "Somewhere",
        "image": "",
        "createdAt": "2023-01-01T00:00:00.000Z",
        "__v": 0
    },
    "role": "buyer"
}
```

## Get Customer by ID

### Request

```http
GET /customer/d741b5deb4f526901732891e
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `id`      | string | Customer's ID      |

### Response

```json
{
  "name": "John Doe",
  "custBalance": 0,
  "message": "Customer data retrieved successfully"
}
```

## Update Customer Balance by ID

### Request

```http
PUT /customer/d741b5deb4f526901732891e/update-balance
```

### Parameters

| Parameter   | Type   | Description                 |
|-------------|--------|-----------------------------|
| `newBalance`| number | New balance for the customer|

### Response

```json
{
  "message": "Customer balance updated successfully",
  "newBalance": 800
}
```

## Get Customer Information

### Request

```http
GET /customer/info/:id
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `id`      | string | Customer's ID      |

### Response

```json
{
  "success": true,
  "data": {
    "countWishlist": 0,
    "countBid": 0,
    "countOrder": 0
  },
  "message": "Information user retrieved successfully"
}
```