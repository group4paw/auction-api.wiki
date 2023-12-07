Delivery API allows you to manage delivery-related functionalities such as creating a delivery detail, updating the shipping cost (ongkir), and retrieving delivery details by ID.

## Endpoints

- `POST /delivery/create`
- `PUT /delivery/:id/update-ongkir`
- `GET /delivery/:id`

## Create Delivery Detail

### Request

```http
POST /delivery/create
```

### Parameters

| Parameter         | Type   | Description                          |
|-------------------|--------|--------------------------------------|
| `idCustomer`      | string | ID of the customer                    |
| `idSeller`        | string | ID of the seller                      |
| `custAddress`     | string | Customer's delivery address           |
| `custPhoneNumber` | string | Customer's phone number               |
| `sellerAddress`   | string | Seller's delivery address             |
| `idInsurance`     | string | ID of the insurance (if applicable)  |
| `ongkir`          | number | Shipping cost                         |

### Response

```json
{
  "success": true,
  "data": {
    "_id": "d741b5deb4f526901732891e",
    "custAddress": "d741b5deb4f526901732891e",
    "ongkir": 0,
    "idCustomer": "d741b5deb4f526901732891e",
    "idSeller": "d741b5deb4f526901732891e",
    "custPhoneNumber": "d741b5deb4f526901732891e",
    "sellerAddress": "d741b5deb4f526901732891e",
    "idInsurance": "d741b5deb4f526901732891e",
    "createdAt": "2023-00-01T00:00:00.000Z",
    "updatedAt": "2023-00-01T00:00:00.000Z",
    "__v": 0
  },
  "message": "Delivery detail created successfully"
}
```

## Update Ongkir by Delivery ID

### Request

```http
PUT /delivery/:id/update-ongkir
```

### Parameters

| Parameter   | Type   | Description             |
|-------------|--------|-------------------------|
| `newOngkir` | number | New shipping cost value |

### Response

```json
{
  "message": "Ongkir updated successfully",
  "updatedDelivery": 150
}
```

## Get Delivery by ID

### Request

```http
GET /delivery/:id
```

### Parameters

| Parameter | Type   | Description          |
|-----------|--------|----------------------|
| `id`      | string | Delivery's ID        |

### Response

```json
{
    "delivery": {
        "_id": "d741b5deb4f526901732891e",
        "custAddress": "d741b5deb4f526901732891e",
        "ongkir": 0,
        "idCustomer": "d741b5deb4f526901732891e",
        "idSeller": "d741b5deb4f526901732891e",
        "custPhoneNumber": "d741b5deb4f526901732891e",
        "sellerAddress": "d741b5deb4f526901732891e",
        "idInsurance": "d741b5deb4f526901732891e",
        "createdAt": "2023-00-01T00:00:00.000Z",
        "updatedAt": "2023-09-01T00:00:00.000Z",
        "__v": 0
    }
}
```