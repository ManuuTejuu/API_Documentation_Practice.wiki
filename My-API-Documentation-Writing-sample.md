This is the technical writing portfolio of Sai Manoj Kumar Nakkina

# Sample Stripe API Documentation

## Introduction
What is Stripe? What is this Stripe API is all about? How can you ise this API for... Financial Services
Stripe API is .............

## How to connect to the Stripe API?
To connect to Stripe API, you need to.....

## How to authenticate to the Stripe API?
To Authenticate to Stripe API, ...........

## What are the Requests and Responses of Stripe API?
The request parameters are .................
The response parameters are ................

## Functionality

How can you use stripe API??
- You can use it to check ur balance.
- You can create charges.
- You can do many more things.

### Balance
You can use balance request to find out the balance available on your credit card.

Only `GET operation` is possible with this request.

`Endpoint` for this operation: `{{baseUrl}}/v1/balance`

#### Responses 
Response will return the standard codes as below:  
Response code `200: OK`  
`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}`  

#### Parameters
Prarameter1: ............. 