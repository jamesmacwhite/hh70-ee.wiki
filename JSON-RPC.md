Similar to the HH40, HH70 and other variants, there is a JSON-RPC web API present, which acts as a layer between the web interface front end and back end hardware to display data.

The API is available at: http://192.168.1.1/jrd/webapi

Some methods don't require authentication and only need a `_TclRequestVerificationKey` and `Referer` value. Others require authentication and in addition to these headers, will also require passing a valid `_TclRequestVerificationToken` as well as a sensible User-Agent string.

`_TclRequestVerificationToken` can be obtained from an authenticated session when logging into the web interface with a web browser. It will be present in the request headers when viewing any settings page when logged in. It will be valid until the session is timed out, when you'll need to log back in to generate another token.

### Example JSON-RPC methods ###

There are a range of get/set calls which can be sent. Here are a few examples of querying the JSON-RPC API.

```
curl --location --request POST 'http://192.168.1.1/jrd/webapi' \
--header '_TclRequestVerificationKey: <YOUR_KEY>' \
--header 'Referer: http://192.168.1.1/index.html' \
--header 'Content-Type: application/json' \
--data-raw '{
  "id": "12",
  "jsonrpc": "2.0",
  "method": "GetSystemStatus",
  "params": {}
}'
```

```
curl --location --request POST 'http://192.168.1.1/jrd/webapi' \
--header '_TclRequestVerificationKey: <YOUR_KEY>' \
--header 'Referer: http://192.168.1.1/index.html' \
--header 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/81.0.4044.138 Safari/537.36' \
--header '_TclRequestVerificationToken: <YOUR_TOKEN>' \
--header 'Content-Type: application/json' \
--data-raw '{
  "id": "12",
  "jsonrpc": "2.0",
  "method": "GetNetworkInfo",
  "params": {}
}'
```

```
curl --location --request POST 'http://192.168.1.1/jrd/webapi' \
--header '_TclRequestVerificationKey: <YOUR_KEY>' \
--header 'Referer: http://192.168.1.1/index.html' \
--header '_TclRequestVerificationToken: <YOUR_TOKEN' \
--header 'User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/81.0.4044.138 Safari/537.36' \
--header 'Content-Type: application/json' \
--data-raw '{
  "id": "12",
  "jsonrpc": "2.0",
  "method": "setFirewallSwitch",
  "params": {
    "wan_ping_status": 1
  }
}'
```