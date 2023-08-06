Returns the tournaments of a competition.

## URL
`GET /v1/competitions/<competition_id>/tournaments`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1/tournaments"

querystring = {"year":"2023"}

response = requests.get(url, params=querystring)

print(response.json())
```

## Response Parameters

| Name    |  Type   | Description          |
| :------:|:-------:|:--------------------:|
|`status` | string  | The status of the API response. Supported values: `success` or `fail`. This field indicates whether the API request was successful or encountered an error.|
|`data`   | array   | An array containing the data returned by the API. This field encapsulates the main payload of the response.|
|`message`| string  | A descriptive message providing information about any encountered errors. This field is populated only when the API response status is `fail`, and it helps identify the specific issue that occurred during the request processing.|

## Example Response
<details open>
<summary>Code 200</summary>
<br>

``` json
{
  "data": [
    {
      "competition_id": 1,
      "end_date": "2023-02-19",
      "id": 37,
      "name": "",
      "poster": "https://www.a1padelglobal.com/imagenes/748eecc796.JPG",
      "start_date": "2023-02-14",
      "url": "https://www.a1padelglobal.com/torneo.aspx?idTorneo=2261"
    },
    {
      "competition_id": 1,
      "end_date": "2023-01-29",
      "id": 39,
      "name": "",
      "poster": "https://www.a1padelglobal.com/imagenes/f6a2dd1ab7.PNG",
      "start_date": "2023-01-27",
      "url": "https://www.a1padelglobal.com/torneo.aspx?idTorneo=2262"
    }
  ],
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
      "message": "The tournaments were not found"
  },
  "status": "fail"
}
```

</details>