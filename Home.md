
# Chelas Internet BOaRd Games API documentation

The base part of the URI path for the bundles API is `/ciborg/api`

The following sections describe each API endpoint.

## popular

Obtain a List of the most popular games




```http
GET /popular
```

- Request:
  - Body: none
- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:

    ```json
      {
        "Games": [
          {
            "name": "name_1",
            "description": "description of game 1",
            "max_playtime": 1
          },
          {
           "name": "name_2",
            "description": "description of game 2",
            "max_playtime": 1
          }
         ]
      }
    ```

---

## Search Games by name

```http
GET /search/:name
```

- Request:
  - Path parameters:
    - name - The game name
  - Body: none
- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body:

    ```json
        {
         "name": "name_1",
         "description": "description of game 1",
         "max_playtime": 1
        }
    ```

  - Errors:
    - 400 and 404 (see Common Error Handling section)

---

## Create Group
Create a group with your favorite games

```http
POST /group
```

- Request:
  - Content-Type: application/json
  - Body:

```json
  {
    "name": "group",
    "description": "description of group 1"
  }

```

- Response:
  - Success:
    - Status code: 201
    - Headers:
      - Location: `/ciborg/api/group/1`
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "status" : "Group create",
        "uri": "/group/1"
      }
    ```
---  
## Get Group Details

```http
GET /group/:id
```
   - Request:
      - Path parameters:
        - id - The group identifier´
      - Content-Type: application/json
       - Body: none
   - Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body:
   ```json
 {
    "index": "group",
    "name": "group Name",
    "description" : "group description",
    "_id" : "group_ID",
    "games": [
              {
            "name": "game_name_1",
            "description": "description of game 1",
            "max_playtime": 1
          },
          {
           "name": "game_name_2",
            "description": "description of game 2",
            "max_playtime": 1
          }
         ]
    }
   ```

   - Errors:
    - 400 and 404 (see Common Error Handling section)
  
---
---  
## Get all Groups 

```http
GET /groups/
```
   - Request:
      - Content-Type: application/json
       - Body: none
   - Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body:
   ```json
{[
 {
    "index": "group",
    "name": "group Name",
    "description" : "group description",
    "_id" : "group_ID",
    "games": [
              {
            "name": "game_name_1",
            "description": "description of game 1",
            "max_playtime": 1
          },
          {
           "name": "game_name_2",
            "description": "description of game 2",
            "max_playtime": 1
          }
         ]
    },
{
    "index": "group",
    "name": "group Name",
    "description" : "group description",
    "_id" : "group_ID",
    "games": [
              {
            "name": "game_name_1",
            "description": "description of game 1",
            "max_playtime": 1
          },
          {
           "name": "game_name_2",
            "description": "description of game 2",
            "max_playtime": 1
          }
         ]
    }
 ]
}
   ```

   - Errors:
    - 400 and 404 (see Common Error Handling section)
  
## Update a Group

```http
PUT /group/:id
```

- Request:
  - Path parameters:
    - id - The group identifier
  - Content-Type: application/json
  - Body:

```json
  {
    "name": "group_1",
    "description": "description of group 1"
  },  

```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "status" : "group updated",
        "uri": "/ciborg/api/group/1"
      }
    ```

  - Errors:
    - 400 and 404 (see Common Error Handling section)
  
---

## Delete a Group

```http
DELETE /group/:id
```

- Request:
  - Path parameters:
    - id - The group identifier
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "status" : "group deleted",
        "uri": "/ciborg/api/group/1"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
  
---

## Associate a Game with a Group

```http
PUT /group/:id/game/:game-name
```

- Request:
  - Path parameters:
    - id - The Group identifier
    - game-name - The game's name
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "status" : "Game associated with a group",
        "uri": "/ciborg/api/group/1"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---
## Remove a game from  a Group

```http
DELETE /group/:id/game/:game-name
```

- Request:
  - Path parameters:
    - id - The Group identifier
    - game-name - The game's name
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "status" : "Game removed from group",
        "uri": "/ciborg/api/group/1"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---

## Get Game List with specified duration

```http
GET /group/:id/:min-dur/:max-dur
```
- Request:
  - Path parameters:
    - id - The group id
    - min - minimum game duration
    - max - maximum game duration
  - Body: none
- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body:

    ```json
        {
        "Games": [
          {
            "name": "name_1",
            "description": "description of game 1",
            "max_playtime": 1
          },
          {
           "name": "name_2",
            "description": "description of game 2",
            "max_playtime": 1
          }
         ]
      } 
        }
    ```

  - Errors:
    - 400 and 404 (see Common Error Handling section)

---

## Common Error Handling

This section describes the error handling that is done in every endpoint that produces these erros. This is presented in a separate section to avoid repeating these descriptions wherever it applies.

Every error response has an `application/json` body with the content described for each error.

### 400 - Bad request

Every time the request contains a URI with and invalid QueryString or a Body with invalid Json content for that specific request, the response has a 400 status code with the following sample body:

- Body:

  ```json
      {
        "error": "The request query string is invalid",
        "uri": "/ciborg/api/group/?InvalidQueryString",
      }
  ```

### 404 - Not found

Every time the request contains a URI for a resource not managed by the API, the response has a 404 status code with the following sample body.

- Body:

  ```json
      {
        "error": "Resource not found",
        "uri": "/ciborg/api/group/notfoundbundle",
      }
  ```