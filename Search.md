Searches for players in a competition by name and side position. By default, it returns the players with the name of Juan.

## URL
`GET /v1/competitions/<competition_id>/search`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1/search"

querystring = {"name":"Juan","side":"drive"}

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

> Please note that the data displayed in this documentation is limited for demonstration purposes only.

``` json
{
  "data": [
    {
      "birth_date": "1991-06-14",
      "birth_place": "Santiago del Estero - Arg",
      "competition_id": 1,
      "games": 28,
      "height": 189,
      "id": 100,
      "image": "https://www.a1padelglobal.com/imagenes/46f405364c.JPG",
      "name": "Juan Martín Cesca",
      "points": 240,
      "ranking": 100,
      "side_position": "DRIVE",
      "teammate_id": 215,
      "teammate_url": "https://www.a1padelglobal.com/fichajugador.aspx?lic=100168",
      "url": "https://www.a1padelglobal.com/fichajugador.aspx?lic=100005",
      "won_games": 11
    },
    {
      "birth_date": "1999-12-22",
      "birth_place": "Buenos Aires - Arg",
      "competition_id": 1,
      "games": 7,
      "height": 178,
      "id": 536,
      "image": "https://www.a1padelglobal.com/imagenes/9f8a44bc08.JPG",
      "name": "Juan Cruz Albornoz",
      "points": 14,
      "ranking": 462,
      "side_position": "DRIVE",
      "teammate_id": 172,
      "teammate_url": "https://www.a1padelglobal.com/fichajugador.aspx?lic=101107",
      "url": "https://www.a1padelglobal.com/fichajugador.aspx?lic=100151",
      "won_games": 2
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
      "message": "The search was unsuccessful"
  },
  "status": "fail"
}
```