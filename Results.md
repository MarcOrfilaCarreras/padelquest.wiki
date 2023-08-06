Returns the results of a tournament.

## URL
`GET /v1/competitions/<competition_id>/tournaments/<tournament_id>/results`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1/tournaments/33/results"

querystring = {"round":"Final","court":"CLUB"}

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
      "competition_id": 1,
      "court": "CLUB",
      "first_set": "6-2",
      "id": 1757,
      "not_presented": false,
      "player1_couple1_id": 274,
      "player1_couple2_id": 3589,
      "player2_couple1_id": 78,
      "player2_couple2_id": 200,
      "round": "Final",
      "second_set": "5-7",
      "third_set": "6-1",
      "tournament_id": 33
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
      "message": "The results were not found"
  },
  "status": "fail"
}
```