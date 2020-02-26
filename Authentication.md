You will need your API key - get on [here](https://web.plant.id/plant-identification-api/)).
There are 3 possible ways of authentication:

# Passing a parameter in POSTed data
Add an `"api_key"` parameter to your request.
eg.
```
"api_key": "abc123"
```

# Basic authentication
        username = "client"
        password = your_api_key

# Header
"Api-Key"
