## Products
### Products list query

| - | - |
|---|---|
| Request type: | **get** |
| Url |  **http://localhost:1323/api/products** |

**Response:**
```json
[
    {
        "Product": {
            "ID": 1,
            "Title": "Coca-Cola",
            "Price": 2.25,
            "Kind": "drink"
        },
        "Amount": 5
    },
    {
        "Product": {
            "ID": 2,
            "Title": "Nuts",
            "Price": 5.55,
            "Kind": "chocolate"
        },
        "Amount": 10
    },
    {
        "Product": {
            "ID": 3,
            "Title": "Pepsi",
            "Price": 2.1,
            "Kind": "drink"
        },
        "Amount": 2
    }
]
```

### Buy Product query

|  |  |
|---|---|
| Request type: | **post** |
| Url |  **localhost:1323/api/products/1/buy** |

Success response
```json
{
  "Amount": 11.75
}
```

Error response
```json
{
  "Amount": 11.75,
  "Err": "No such product"
}
```



