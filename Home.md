When you make requests to TDS APIs, provide a signature to verify your identity and ensure data security. This topic describes how to generate a signature in a request.

# A SSL/TLS
Requests shall be sent to endpoints in secure ```HTTP``` format. ```HTTP``` formats are not accepted. Example ```https://tdsvendor.com/tds```.

# A HMAC SIGNATURE CREATION

Example string input that will be part of the HMAC hash (this is in exact order):

AccessKey: this is the GUID that represents the client or organization ID. This is public and unique to each organization. Example: ```“649341d1-0250-480c-b221-8f6a456ac7e8”```

Timestamp: 13-digit standard timestamp in string format (the number of milliseconds elapsed since the epoch). Example: ```“1691351564000”```

Nonce: the universally unique identifier (UUID) generated for each API request. Combined with the timestamp, the UUID ensures the uniqueness of API requests. Example: ```“649341d1-0250-480c-b221-8f6a456ac7e8”```

HTTP Method: Capital letters for the HTTP method.  Example: ```“GET”, “POST”, “DELETE”``` etc.

The body of the request hashed by SHA256: Example body would be: 
```{ "Type": "trips", "Version": "v1", "Body":"blah"}```
 
The sending URL : Example: ```“/api/tds"```

The HMAC signature can be in the header as “sign”: “HMAC signature” OR in the URL as “mac=HMAC signature”.

