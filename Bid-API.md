# Bid API

Bid API allows you to manage bids in the auction system. Users can retrieve bids for a specific auction, get auctions by a specific bidder, and more.

## Endpoints

- `GET /bid/:auctionId`
- `GET /bid/user/:userId`

## Get Bids by Auction ID

### Request

```http
GET /bid/d741b5deb4f526901732891e
```

### Parameters

| Parameter  | Type   | Description               |
|------------|--------|---------------------------|
| `auctionId`| string | ID of the auction          |

### Response

```json
[
    {
        "_id": "d741b5deb4f526901732891e",
        "bidder": {
            "name": "John Doe",
            "username": "johndoe",
            "image": "image.jpg",
            "_id": "d741b5deb4f526901732891e"
        },
        "auction": "d741b5deb4f526901732891e",
        "amount": 1000,
        "bidDate": "2023-01-01T00:00:00.000Z",
        "__v": 0
    }
]
```

## Get Auctions by Bidder

### Request

```http
GET /bid/user/d741b5deb4f526901732891e
```

### Parameters

| Parameter | Type   | Description        |
|-----------|--------|--------------------|
| `userId`  | string | ID of the bidder   |

### Response

```json
[
    {
        "_id": "d741b5deb4f526901732891e",
        "bidder": "d741b5deb4f526901732891e",
        "auction": "d741b5deb4f526901732891e",
        "amount": 1000,
        "bidDate": "2023-01-01T00:00:00.000Z",
        "__v": 0
    }
]
```