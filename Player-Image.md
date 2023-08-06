This API route returns the image of a specific player in a given competition.

## URL
`GET /v1/competitions/<competition_id>/player/<player_id>/image`

## Example Request
``` python
import requests

url = "http://127.0.0.1/v1/competitions/1/player/2/image"

response = requests.get(url)

with open("downloaded_image.png", "wb") as f:
    f.write(response.content)
```

## Response Parameters

| Name    |  Type   | Description          |
| :------:|:-------:|:--------------------:|
|`status` | string  | The status of the API response. Supported values: `success` or `fail`. This field indicates whether the API request was successful or encountered an error. This field is populated only when an image was not sent with the request.|
|`data`   | array   | An array containing the data returned by the API. This field encapsulates the main payload of the response. This field is populated only when an image was not sent with the request.|
|`message`| string  | A descriptive message providing information about any encountered errors. This field is populated only when the API response status is `fail` and an image was not sent with the request, and it helps identify the specific issue that occurred during the request processing.|

## Example Response
<details open>
<summary>Code 200</summary>
<br>

![alt text](https://www.a1padelglobal.com/imagenes/1b2f38b895.JPG)

</details>

<details>
<summary>Code 206</summary>
<br>

``` json
{
  "data": {
      "message": "Image not found"
  },
  "status": "fail"
}
```