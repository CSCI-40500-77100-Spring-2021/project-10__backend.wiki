## Authorization Header
### Authenticating Requests: Using the Authorization Header
The HTTP Authorization Header used to send Amplify JWT tokens provides authentication information for us. All operations, except POST requests or miscellaneous requests that are signed by using query parameters, use the Authorization request header to provide authentication information. 

_Code Snippet_
```
 public static void get(String url, ResultCallback<ResponseBody, IOException> responseEvent) {
        Auth.retrieveJWTToken(new ResultCallback<String, Exception>() {
            @Override
            public void onSuccess(String token) {
                Request request = new Request.Builder()
                        .url(GetRequestURL(url))
                        .header("Authorization", token)
                        .build();
```


## Data In Transit Encrypted 
All of our data in transit is encrypted. We use HTTPS Protocol for all communications.

Hypertext Transfer Protocol Secure (HTTPS) is used for secure communication, the communication protocol implemented is encrypted using ... . 

HTTPS Protocols provide authentication of accesssed source and protection of privacy and integrity of exchanged data while it is in transit as it is bidirectionally encrypted between a client and server. It protects users against man-in-the-middle attacks, eavesdropping and tampering.

- Are we using symmetric encryption or asymmetric? Do we use SSL or TSL?
- What hashing algorithm does this use?


