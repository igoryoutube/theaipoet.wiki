## Description

This endpoint retrieves a random poem from the poem database.

## Swimlane

![Flow Diagram](https://static.swimlanes.io/29dd78c9f95a59787ced0af63632946e.png)

## URL

`/api/v1/poems/random`

## Method

`GET`

## Reponse

### Successful response

#### Status Code

`HTTP 200 OK`

#### Response Body

```json
{
  "id": 1,
  "poem-text":"Some text"
}
```

### Error Response

#### Status Code

`HTTP 500 Internal Server Error`

