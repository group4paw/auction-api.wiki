The Payment API allows you to manage payment-related functionalities such as creating a payment, retrieving payments, getting payment history by user ID and role, updating payment status to paid or failed, getting payments by status, getting payments by date, topping up customer balance, and updating balance.

## Endpoints

- `POST /payment`
- `GET /payment`
- `GET /payment/:userId/:role`
- `GET /payment/status/:status`
- `PUT /payment/paid`
- `PUT /payment/failed`
- `GET /payment/date`
- `POST /payment/topup`
- `PUT /payment/topup`

## Create Payment

### Request

```http
POST /payment
```

### Parameters

| Parameter           | Type   | Description               |
|---------------------|--------|---------------------------|
| `idDelivery`        | string | ID of the delivery        |
| `idPainting`        | string | ID of the painting        |
| `idInsurance`       | string | ID of the insurance       |
| `lastBidPrice`      | number | Last bid price            |
| `sellerId`          | string | ID of the seller          |
| `customerId`        | string | ID of the customer        |

### Response

```json
{
  "success": true,
  "data": {
    "_id": "d741b5deb4f526901732891e",
    "idDelivery": "d741b5deb4f526901732891e",
    "idPainting": "d741b5deb4f526901732891e",
    "idInsurance": "d741b5deb4f526901732891e",
    "lastBidPrice": 0,
    "totalPurchase": 0,
    "status": "Paid",
    "sellerId": "d741b5deb4f526901732891e",
    "customerId": "d741b5deb4f526901732891e",
    "paymentDate": "2023-01-01T00:00:00.000Z",
    "__v": 0
  },
  "message": "Payment created successfully"
}
```

## Get All Payments

### Request

```http
GET /payment
```

### Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "d741b5deb4f526901732891e",
      "idDelivery": "d741b5deb4f526901732891e",
      "idPainting": "d741b5deb4f526901732891e",
      "idInsurance": "d741b5deb4f526901732891e",
      "lastBidPrice": 12,
      "totalPurchase": 17,
      "status": "Paid",
      "sellerId": "d741b5deb4f526901732891e",
      "customerId": "d741b5deb4f526901732891e",
      "paymentDate": "2023-01-01T00:00:00.000Z",
      "__v": 0
    }
  ],
  "message": "Payments retrieved successfully"
}
```

## Get Payment History

### Request

```http
GET /payment/:userId/:role
```

### Parameters

| Parameter | Type   | Description            |
|-----------|--------|------------------------|
| `userId`  | string | ID of the user          |
| `role`    | string | Role of the user (Customer/Seller) |

### Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "d741b5deb4f526901732891e",
      "idDelivery": "d741b5deb4f526901732891e",
      "idPainting": "d741b5deb4f526901732891e",
      "idInsurance": "d741b5deb4f526901732891e",
      "lastBidPrice": 12,
      "totalPurchase": 17,
      "status": "Paid",
      "sellerId": "d741b5deb4f526901732891e",
      "customerId": "d741b5deb4f526901732891e",
      "paymentDate": "2023-01-01T00:00:00.000Z",
      "__v": 0
    }
  ],
  "message": "Payment history retrieved successfully"
}
```

## Get Payments by Status

### Request

```http
GET /payment/status/:status
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `status`  | string | Payment status     |

### Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "d741b5deb4f526901732891e",
      "idDelivery": "d741b5deb4f526901732891e",
      "idPainting": "d741b5deb4f526901732891e",
      "idInsurance": "d741b5deb4f526901732891e",
      "lastBidPrice": 12,
      "totalPurchase": 17,
      "status": "Paid",
      "sellerId": "d741b5deb4f526901732891e",
      "customerId": "d741b5deb4f526901732891e",
      "paymentDate": "2023-01-01T00:00:00.000Z",
      "__v": 0
    }
  ],
  "message": "Payments retrieved successfully"
}
```

## Update Payment Status to Paid

### Request

```http
PUT /payment/paid
```

### Response

```json
{
  "success": true,
  "data":  {
      "_id": "d741b5deb4f526901732891e",
      "idDelivery": "d741b5deb4f526901732891e",
      "idPainting": "d741b5deb4f526901732891e",
      "idInsurance": "d741b5deb4f526901732891e",
      "lastBidPrice": 12,
      "totalPurchase": 17,
      "status": "Paid",
      "sellerId": "d741b5deb4f526901732891e",
      "customerId": "d741b5deb4f526901732891e",
      "paymentDate": "2023-01-01T00:00:00.000Z",
      "__v": 0
    },
  "message": "Payment status updated to paid successfully"
}
```

## Update Payment Status to Failed

### Request

```http
PUT /payment/failed
```

### Response

```json
{
  "success": true,
  "data":  {
      "_id": "d741b5deb4f526901732891e",
      "idDelivery": "d741b5deb4f526901732891e",
      "idPainting": "d741b5deb4f526901732891e",
      "idInsurance": "d741b5deb4f526901732891e",
      "lastBidPrice": 12,
      "totalPurchase": 17,
      "status": "Paid",
      "sellerId": "d741b5deb4f526901732891e",
      "customerId": "d741b5deb4f526901732891e",
      "paymentDate": "2023-01-01T00:00:00.000Z",
      "__v": 0
    },
  "message": "Payment status updated to failed successfully"
}
```

## Get Payments by Date

### Request

```http
GET /payment/date
```

### Parameters

```json
{
  "startDate": "2023-01-01",
  "endDate": "2023-12-31"
}
```

### Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "d741b5deb4f526901732891e",
      "idDelivery": "d741b5deb4f526901732891e",
      "idPainting": "d741b5deb4f526901732891e",
      "idInsurance": "d741b5deb4f526901732891e",
      "lastBidPrice": 12,
      "totalPurchase": 17,
      "status": "Paid",
      "sellerId": "d741b5deb4f526901732891e",
      "customerId": "d741b5deb4f526901732891e",
      "paymentDate": "2023-01-01T00:00:00.000Z",
      "__v": 0
    }
  ],
  "message": "Payments retrieved successfully"
}
```

## Top-Up Balance

### Request

```http
POST /payment/topup
```

### Parameters

```json
{
  "amount": 0,
  "userId": "d741b5deb4f526901732891e"
}
```

### Response

```json
{
  "success": true,
  "data": {
    "_id": "d741b5deb4f526901732891e",
    "idCustomer": "d741b5deb4f526901732891e",
    "topupId": "topup-000000000",
    "amount": 0,
    "status": "Success",
     "__v": 0
  },
  "token": "midtransToken",
  "message": "Payment created successfully"
}
```

## Update Balance

### Request

```http
PUT /payment/topup
```

### Parameters

```json
{
  "orderId": "d741b5deb4f526901732891e"
}
```

### Response

```json
{
  "success": true,
  "customer": {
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
  "message": "Payment status updated to paid successfully"
}
```