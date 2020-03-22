# the github Premium API documentation

The base part of the URI path for the API is `/githubPremium`

The following sections describe each API endpoint.

## project

Insert a project

```http
POST /project
```

- Request:
  - Content-Type: application/json
  - Body:

```json
 {
	"name": {
		"value" : "Project Name"
	},
	"description" : {
		"value" : "Project Description"
	}
}
```

- Response:
  - Success:
    - Status code: 201
    - Headers:
      - Location: `/githubPremium/project/:id`
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "project location",
        "details": "Project successfully created"
      }
    ```

---

## Get a Project

```http
GET /project/:id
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
    "name": {
        "value": "project Name"
    },
    "description": {
        "value": "Project description"
    },
    "id": "project UUID",
    "labels": [
        {
            "value": "project label"
        }
    ],
    "issues": [
        {
            "name": {
                "value": "issue name"
            },
            "allowedLabels": [
                {
                    "value": "label allowed"
                }
            ],
            "id": "Issue UUID",
            "state": "issue state",
            "labels": [
                   {"value" : "the allowed label"}
               ],
            "comments": [
                {
                    "value": "issue comment",
                    "id": "Comment UUID",
                    "date": "Comment post date"
                },
                {
                    "value": "another issue comment",
                    "id": "Another comment UUID",
                    "date": "Comment post date"
                },
            ]
        }


- Errors:
    - 400 and 404 (see Common Error Handling section)

---

## Update a Group

```http
PUT /project/:id
```

- Request:
  - Path parameters:
    - id - The Project identifier
  - Content-Type: application/json
  - Body:

```json
    {
	"name": {
		"value" : "new Name"
	}, 
	"description": {
		"value": "new Description"
	}
}

```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "project location",
        "details": "Project successfully updated"
      } 
    ```

  - Errors:
    - 400 and 404 (see Common Error Handling section)

---

## Delete a Project

```http
DELETE /project/:id
```

- Request:
  - Path parameters:
    - id - The project identifier
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "project location",
        "details": "Project successfully deleted"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
 
---
 
## Associate one or more Labels with a Project

```http
PUT /project/:id/labels
```

- Request:
  - Path parameters:
    - id - The Project identifier
  - Content-Type: application/json
  - Body: 
     ```json
     [
	{ "value" : "Label1"},
	{ "value" : "Label2"}, 
	{ "value" : "Label3"}
    ]
    ```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "project location",
        "details": "Label associated with the project"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---

 ## Remove a Label from a Project

```http
DELETE project/:id/label/:label
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - label - The label's value
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
     {
        "instance" : "project location",
        "details": "Label removed from the project"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---

## Associate Issue with a Project

```http
PUT /project/:id/issue
```

- Request:
  - Path parameters:
    - id - The Project identifier
  - Content-Type: application/json
  - Body: 
     ```json
    {
	"name" : { 
		"value" : "Issue value"
		
	}
     }
    ```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "project location",
        "details": "Issue associated with the project"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---

## Remove an Issue from a Project

```http
DELETE /project/:id/issue/:issueId
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The issue identifier
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
     {
        "instance" : "project location",
        "details": "Issue removed from the project"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)

## Insert an Issue

```http
POST /project/:id/issue/:issueId
```

- Request:
  - Content-Type: application/json
  - Body:

```json
 {
	"name": {
		"value" : "Issue Name"
	}
}
```

- Response:
  - Success:
    - Status code: 201
    - Headers:
      - Location: `/githubPremium/project/:id/issue/:issueId`
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "Issue location",
        "details": "Issue successfully created"
      }
    ```

---

---
## Get an Issue

```http
GET /project/:id/issue/:issueId
```

- Request:
  - Body: none
- Response:
  - Success:
    - Status code: 200
    - Path parameters:
     - id - The Project identifier
     - issueId - The Issue identifier
    - Content-Type: application/json
    - Body example:

    ```json
        {
            "name": {
                "value": "issue name"
            },
            "allowedLabels": [
                {
                    "value": "label allowed"
                }
            ],
            "id": "Issue UUID",
            "state": "issue state",
            "labels": [
                   {"value" : "the allowed label"}
               ],
            "comments": [
                {
                    "value": "issue comment",
                    "id": "Comment UUID",
                    "date": "Comment post date"
                },
                {
                    "value": "another issue comment",
                    "id": "Another comment UUID",
                    "date": "Comment post date"
                },
            ]
        }


- Errors:
    - 400 and 404 (see Common Error Handling section)

---

## Update an Issue

```http
PUT project/:id/issue/:issueId
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The issue identifier
  - Content-Type: application/json
  - Body:

```json
    {
	"name": {
		"value" : "new Name"
	}
    }
```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "Issue location",
        "details": "Issue successfully updated"
      } 
    ```

  - Errors:
    - 400 and 404 (see Common Error Handling section)

---

## Change an Issue state

```http
PUT project/:id/issue/:issueId/:state
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The issue identifier
    - state - The new state
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "Issue location",
        "details": "Issue state successfully changed"
      } 
    ```

  - Errors:
    - 400 and 404 (see Common Error Handling section)

---

## Associate a Label with an Issue

```http
PUT /project/:id/issue/:issueId/label/:label
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The Issue identifier
    - label - The label to associate
  - Content-Type: application/json
  - Body: 
    none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "Issue location",
        "details": "Label associated with the Issue"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---

## Remove a Label from an Issue

```http
DELETE /project/:id/issue/:issueId/label/:label
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The issue identifier
    -label - the label to remove
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
     {
        "instance" : "Issue location",
        "details": "Label removed from the Issue "
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)

---

## Associate a comment with an Issue

```http
PUT /project/:id/issue/:issueId/comment
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The Issue identifier
  - Content-Type: application/json
  - Body: 
     ```json
      {
        "value": "Comment added"
      }
    ```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "instance" : "Issue location",
        "details": "Comment associated with the Issue"
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---

## Remove a Label from an Issue

```http
DELETE /project/:id/issue/:issueId/comment/:commentId

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The issue identifier
    - commentId - the comment to remove
  - Content-Type: application/json
  - Body: none

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
     {
        "instance" : "Issue location",
        "details": "Comment removed from the Issue "
      }
    ```

  - Errors:
    - 404 (see Common Error Handling section)





