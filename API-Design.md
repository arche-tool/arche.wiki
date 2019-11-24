# API design #
***

Here are the expected API endpoints provided by the serverless backend:

`POST`  
`/user/{email}` `(body -> ANG file)`  
`{email: xxx@vvv.vvv, result: "OK"|{Failed: {Reason: "Not valid ANG file"}}}`  

`GET`  
`/input/{ANG_HASH}`  
`{email: xxx@vvv.vvv, result: "OK"|{Failed: {Reason: "Not valid ANG file"}}}`  
