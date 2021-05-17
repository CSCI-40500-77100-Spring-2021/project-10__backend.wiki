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



## HTTPS Protocol for all communications 

