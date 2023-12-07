Order API allows you to manage order-related functionalities such as creating an order, retrieving orders by seller or buyer ID, checking out an order, refunding balance, and getting order details by ID.

## Endpoints

- `POST /order`
- `GET /order/seller/:id`
- `GET /order/buyer/:id`
- `PUT /order/checkout/:id`
- `PUT /order/refund/:id`
- `GET /order/:id`

## Create Order

### Request

```http
POST /order
```

### Parameters

| Parameter       | Type   | Description               |
|-----------------|--------|---------------------------|
| `idAuction`     | string | ID of the auction          |
| `idSeller`      | string | ID of the seller           |
| `idCustomer`    | string | ID of the customer         |
| `highestBid`    | number | Highest bid amount         |
| `title`         | string | Title of the order         |
| `image`         | string | Image URL of the order     |
| `expiredDate`   | string | Expiry date of the order   |
| `idPainting`    | string | ID of the painting         |

### Response

```json
{
  "success": true,
  "order": {
	  "_id": "d741b5deb4f526901732891e",
	  "idAuction": "d741b5deb4f526901732891e",
	  "idPainting": "d741b5deb4f526901732891e",
	  "highestBid": 0,
	  "title": "Lorem ipsum",
	  "image": "image.jpg",
	  "idSeller": "d741b5deb4f526901732891e",
	  "seller": "John Doe",
	  "idCustomer": "d741b5deb4f526901732891e",
	  "customer": "John Doe",
	  "addressFrom": "Somewhere",
	  "addressTo": "Somewhere",
	  "totalPrice": 11500,
	  "expiredDate": "2023-01-01T00:00:00.000Z",
	  "status": "Paid",
	  "createdAt": "2023-01-01T00:00:00.000Z",
	  "updatedAt": "2023-01-01T00:00:00.000Z",
	  "__v": 0,
	  "phoneNumber": "08122227777"
	}
}
```

## Get Orders by Seller ID

### Request

```http
GET /order/seller/:id
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `id`      | string | Seller's ID         |

### Response

```json
{
  "success": true,
  "order": [
    	{
	  "_id": "d741b5deb4f526901732891e",
	  "idAuction": "d741b5deb4f526901732891e",
	  "idPainting": "d741b5deb4f526901732891e",
	  "highestBid": 0,
	  "title": "Lorem ipsum",
	  "image": "image.jpg",
	  "idSeller": "d741b5deb4f526901732891e",
	  "seller": "John Doe",
	  "idCustomer": "d741b5deb4f526901732891e",
	  "customer": "John Doe",
	  "addressFrom": "Somewhere",
	  "addressTo": "Somewhere",
	  "totalPrice": 11500,
	  "expiredDate": "2023-01-01T00:00:00.000Z",
	  "status": "Paid",
	  "createdAt": "2023-01-01T00:00:00.000Z",
	  "updatedAt": "2023-01-01T00:00:00.000Z",
	  "__v": 0,
	  "phoneNumber": "08122227777"
	}
  ]
}
```

## Get Orders by Buyer ID

### Request

```http
GET /order/buyer/:id
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `id`      | string | Buyer's ID          |

### Response

```json
{
  "success": true,
  "order": [
    	{
	  "_id": "d741b5deb4f526901732891e",
	  "idAuction": "d741b5deb4f526901732891e",
	  "idPainting": "d741b5deb4f526901732891e",
	  "highestBid": 0,
	  "title": "Lorem ipsum",
	  "image": "image.jpg",
	  "idSeller": "d741b5deb4f526901732891e",
	  "seller": "John Doe",
	  "idCustomer": "d741b5deb4f526901732891e",
	  "customer": "John Doe",
	  "addressFrom": "Somewhere",
	  "addressTo": "Somewhere",
	  "totalPrice": 11500,
	  "expiredDate": "2023-01-01T00:00:00.000Z",
	  "status": "Paid",
	  "createdAt": "2023-01-01T00:00:00.000Z",
	  "updatedAt": "2023-01-01T00:00:00.000Z",
	  "__v": 0,
	  "phoneNumber": "08122227777"
        }
  ]
}
```

## Checkout Order

### Request

```http
PUT /order/checkout/:id
```

### Parameters

| Parameter | Type   | Description                   |
|-----------|--------|-------------------------------|
| `id`      | string | Order's ID                    |
| `idCustomer`| string| ID of the customer            |
| `shipTo`  | string | Shipping address              |
| `phone`   | string | Customer's phone number        |
| `price`   | number | Total price of the order       |

### Response

```json
{
  "success": true,
  "buyer": {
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
  }
}
```

## Refund Balance

### Request

```http
PUT /order/refund/:id
```

### Parameters

| Parameter | Type   | Description                   |
|-----------|--------|-------------------------------|
| `id`      | string | Auction's ID                  |

### Response

```json
{
  "success": true,
  "auction": {
	"_id": "d741b5deb4f526901732891e",
	"owner": "8c3c8f2093c1fc917de69f4a",
	"startingPrice": 210,
	"reservePrice": 250,
	"startDate": "2023-09-09T17:00:00.000Z",
	"endDate": "2023-09-11T17:00:00.000Z",
	"idPainting": 0,
	"bidders": [],
	"__v": 0,
	"status": "over"
    }
}
```

## Get Order by ID

### Request

```http
GET /order/:id
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `id`      | string | Order's ID         |

### Response

```json
{
  "success": true,
  "order": {
	  "_id": "d741b5deb4f526901732891e",
	  "idAuction": "d741b5deb4f526901732891e",
	  "idPainting": "d741b5deb4f526901732891e",
	  "highestBid": 0,
	  "title": "Lorem ipsum",
	  "image": "image.jpg",
	  "idSeller": "d741b5deb4f526901732891e",
	  "seller": "John Doe",
	  "idCustomer": "d741b5deb4f526901732891e",
	  "customer": "John Doe",
	  "addressFrom": "Somewhere",
	  "addressTo": "Somewhere",
	  "totalPrice": 11500,
	  "expiredDate": "2023-01-01T00:00:00.000Z",
	  "status": "Paid",
	  "createdAt": "2023-01-01T00:00:00.000Z",
	  "updatedAt": "2023-01-01T00:00:00.000Z",
	  "__v": 0,
	  "phoneNumber": "08122227777"
        }
}
```

**Note:** Make sure to replace placeholders such as `orderId`, `id`, `customerId`, etc., with actual data.

Feel free to extend this documentation by adding more details about each endpoint, request/response examples, and any additional information relevant to your API.