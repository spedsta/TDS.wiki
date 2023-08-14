

# SSL/TLS
Requests shall be sent to endpoints in secure ```HTTP``` format. ```HTTP``` formats are not accepted. Example ```https://tdsvendor.com/tds```.

# HMAC SIGNATURE CREATION

HMAC-SHA256 is used in API services to create a message digest.

Example string input that will be part of the HMAC hash (this is in exact order):

**client_id**: this is the GUID that represents the client or organization ID. This is public and unique to each organization. Example: ```“649341d1-0250-480c-b221-8f6a456ac7e8”```

**timestamp**: 13-digit standard timestamp of the current time in string format (the number of milliseconds elapsed since the epoch). Example: ```“1691351564000”```

**nonce**: the universally unique identifier (UUID) generated for each API request. Combined with the timestamp, the UUID ensures the uniqueness of API requests. Example: ```“588841d1-0250-480c-b221-8f6a456ac7e8”```

**HTTP Method**: Capital letters for the HTTP method.  Example: ```“GET”``` etc.

**The body of the request hashed by SHA256**: Example body would be: 
```{ "Type": "trips", "Version": "v1", "Body":"blah"}```
 
**The sending URL** : Example: ```“/api/tds"```

Given the above examples, the INPUT_STRING which is input to the SHA256 hash function would be (+ sign below indicates concatenation of the string and not a + sign in the string):
INPUT_STRING = 
```649341d1-0250-480c-b221-8f6a456ac7e8+1691351564000+588841d1-0250-480c-b221-8f6a456ac7e8+GET+{ "Type": "trips", "Version": "v1", "Body":"blah"}+/api/tds```

**NOTE**: The JSON body in the above example would be SHA256 message digest of the body

The output SIGNATURE_STRING in the above example could be ```e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855```.


The HMAC parameters of ```client_id```,```timestamp``` and ```nonce``` are sent in the "Authorization" header and separated by colons:
```AUTHORIZATION: SIGNATURE_STRING:client_id:timestamp:nonce```

Given the examples above then the example header would be:

```AUTHORIZATION: e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855:649341d1-0250-480c-b221-8f6a456ac7e8:1691351564000:588841d1-0250-480c-b221-8f6a456ac7e8```