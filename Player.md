Retrieves the details of a specific player in a competition by their ID.

## URL
`GET /v1/competitions/<competition_id>/player/<player_id>`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1/player/2"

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

``` json
{
  "data": [
    {
      "birth_date": "1998-01-27",
      "birth_place": "Salta - Arg",
      "competition_id": 1,
      "games": 132,
      "height": 175,
      "id": 2,
      "image": "https://www.a1padelglobal.com/imagenes/1b2f38b895.JPG",
      "name": "Maximiliano Arce Simo",
      "points": 13015,
      "ranking": 1,
      "side_position": "DRIVE",
      "teammate_id": 3,
      "teammate_url": "https://www.a1padelglobal.com/fichajugador.aspx?lic=100103",
      "url": "https://www.a1padelglobal.com/fichajugador.aspx?lic=100102",
      "won_games": 112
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
      "message": "The requested player was not found"
  },
  "status": "fail"
}
```