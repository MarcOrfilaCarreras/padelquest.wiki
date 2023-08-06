Returns one tournament.

## URL
`GET /v1/competitions/<competition_id>/tournaments/<tournament_id>`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1/tournaments/34"

response = requests.get(url, headers=headers)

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
    "competition_id": 1,
    "end_date": "2023-04-16",
    "id": 34,
    "name": "",
    "poster": "https://www.a1padelglobal.com/imagenes/2da3cf8a39.JPG",
    "start_date": "2023-04-08",
    "url": "https://www.a1padelglobal.com/torneo.aspx?idTorneo=2282"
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
      "message": "The tournament was not found"
  },
  "status": "fail"
}
```

</details>