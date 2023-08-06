Returns the tournaments of a player.

## URL
`GET /v1/competitions/<competition_id>/player/<player_id>/tournaments`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1/player/2/tournaments"

response = requests.get(url)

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

> Please note that the data displayed in this documentation is limited for demonstration purposes only.

``` json
{
  "data": [
    {
      "competition_id": 1,
      "end_date": "2021-12-12",
      "id": 3,
      "name": "",
      "poster": "https://www.a1padelglobal.com/imagenes/67ffc0d685.JPG",
      "start_date": "2021-12-08",
      "url": "https://www.a1padelglobal.com/torneo.aspx?idTorneo=2213"
    },
    {
      "competition_id": 1,
      "end_date": "2021-11-14",
      "id": 4,
      "name": "",
      "poster": "https://www.a1padelglobal.com/imagenes/c6d7782305.JPG",
      "start_date": "2021-11-08",
      "url": "https://www.a1padelglobal.com/torneo.aspx?idTorneo=2212"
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