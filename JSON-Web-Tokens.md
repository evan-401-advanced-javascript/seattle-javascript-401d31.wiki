JSON web tokens are made up of 3 parts. A head, payload, and a signature and are period delimited. the structure looks like this: head.payload.signature and an example looks like this: 

![](https://cdn.auth0.com/content/jwt/encoded-jwt3.png)

* The header has 2 parts. The type of token and the signing method.
* Payloads contains claims and any additional info.
* The signature is used to indicate that the message was unaltered. 