This is the technical writing portfolio of Sai Manoj Kumar Nakkina

# Sample Stripe API Documentation

## Introduction
What is Stripe? What is this Stripe API is all about? How can you ise this API for... Financial Services
Stripe API is ... [Stripe API Documentation](https://docs.stripe.com/api).
The Stripe API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). Our API has predictable resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

You can use the Stripe API in test mode, which doesn’t affect your live data or interact with the banking networks. The API key you use to [authenticate](https://docs.stripe.com/api/authentication) the request determines whether the request is live mode or test mode.

The Stripe API doesn’t support bulk updates. You can work on only one object per request.

The Stripe API differs for every account as we release new [versions](https://docs.stripe.com/api/versioning) and tailor functionality.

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