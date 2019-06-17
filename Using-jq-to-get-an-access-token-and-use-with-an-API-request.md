[jq](https://stedolan.github.io/jq/) is a lightweight and flexible command-line JSON processor, it's very useful for slicing, filtering and mapping JSON data on the command line.

Particularly useful when using with CURL, as you can see below.

### Using jq to get the access token (.access_token)

`TOKEN=$(curl -s -X POST -H 'Accept: application/json' -H 'Content-Type: application/json' --data '{"username":"{username}","password":"{password}","rememberMe":false}' https://{hostname}/api/authenticate | jq -r '.access_token')`

### Using the token on an API request

`curl -H 'Accept: application/json' -H "Authorization: Bearer ${TOKEN}" https://{hostname}/api/addresses -k`