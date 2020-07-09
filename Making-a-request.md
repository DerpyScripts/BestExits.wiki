### Request URL
The URL of your request must start with the following base URL:
```
https://arturs.site/apis/bestexits
```
Followed by one of the following endpoints:
* [/platform/predict](https://github.com/DerpyScripts/BestExits/wiki/Predict-platform-that-train-will-stop-at)
* [/platform/exits](https://github.com/DerpyScripts/BestExits/wiki/Predict-the-best-exits-from-a-train)
* [/platform/interchanges]()

All data must be passed as query parameters, and you must send the request using the GET method. Any other method will be rejected.

### Authentication
At present, data is free to access so authentication is not necessary. However, rate limiting may be introduced in the future so it is recommended that you contact me ([Twitter](https://twitter.com/derpyscripts)/[Instagram](https://instagram.com/arturs.dob)) to get a personal API key which will prevent rate limiting. The API key must be passed in the optional query parameter `api_key`.
> When using an API key, it's recommended that you make your requests server-side, so that users can't find and use your key.