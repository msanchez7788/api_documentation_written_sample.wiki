This is the technical writing portfolio of ms. 
# sample stripe api documentation
## Introduction
what is stripe. what's this API all about. Use this API for financial managed of online stores. 
## How to connect to the stripe API
--- To connect to the stripe API, you need to use the https://api.stripe.com base url.
You also need to register for an account on stripe.com, to be able to get full access. 

## How to authenticate to the Stripe API
Go to the Stripe website, authenticate it, and obtain the API key.
Stripe API supports the following types of authentication:
- bearer token - use this as an example.
Give an example of how it may look like. 
Authorization: curl https://api.stripe.com/v1/charges \
  -u sk_test_51Qty2vFFJG09tBLUNMejQ5Bf9MFn1Hc6MJCWY4CGE2XxsOxlJqVW7WbpB3KS6q5oAbKmh3c4x8dJPPvyq7j58syy00B3hyawzp:
## Requests and Responses of the Stripe API
What are the requests you can use. 
What can you expect as a response. 
400 Bad Request

## Functionality
What can one do using the stripe API. 
* As a developer you can use it to create balances, balance transactions, chargers, and events. 
* Learn about balances.

### Balance
You can use the balance request to find out what the budget is on a credit card. 

`GET` operation is possible only for this request:
End point for this operation: 

`{{baseUrl}}/v1/balance`

#### Responses
Responses will return standard codes.

Response Code `200: OK`
`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": false,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "usd",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

#### Parameters: 

`Parameter1` - This is when it should be used. Type; optional/mandatory. Do we have prefixed values.
`sk_test_51Qty2vFFJG09tBLUNMejQ5Bf9MFn1Hc6MJCWY4CGE2XxsOxlJqVW7WbpB3KS6q5oAbKmh3c4x8dJPPvyq7j58syy00B3hyawzp`
