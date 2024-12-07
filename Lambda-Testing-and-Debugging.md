To do the isolation test for Lambda part, create Test event in Lambda Console:

 - Template: choose **API Gateway HTTP API**

[Image]

 - Event JSON: only add or change the double asterisks highlighted part into the given payload.

```
{
    "version":"2.0",
    ...
    "headers": {
        "Header1": "value1",
        "Header2": "value1,value2"**,**
        **"x-api-password": "{value}"**
    },
    ...
    "body": "{\r\n **"image_data": "{image data encoded via base64}"** \r\n}",
    "pathParameters": {
        "parameter1":"value1"
    },
    ...
}
```