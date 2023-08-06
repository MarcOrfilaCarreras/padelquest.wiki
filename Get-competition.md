Retrieves the details of a specific competition by its ID.

## URL
`GET /v1/competitions/<competition_id>`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1"

response = requests.get(url)

print(response.json())
```

## Response Parameters

| Name    |  Type   | Description          |
| :------:|:-------:|:--------------------:|
|`status` | string  | The status of the API response. Supported values: `success` or `fail`. This field indicates whether the API request was successful or encountered an error.|
|`data`   | object   | An object containing the data returned by the API. This field encapsulates the main payload of the response.|
|`message`| string  | A descriptive message providing information about any encountered errors. This field is populated only when the API response status is `fail`, and it helps identify the specific issue that occurred during the request processing.|

## Example Response
<details open>
<summary>Code 200</summary>
<br>

``` json
{
  "data": {
    "id": 1,
    "last_update": "2023-08-05",
    "name": "A1 Padel Global",
    "url": "https://www.a1padelglobal.com/"
  },
  "status": "success"
}
```

</details>

<details>
<summary>Code 206</summary>
<br>

``` json
{
  "data": {
      "message": "The requested competition was not found"
  },
  "status": "fail"
}
```

</details>