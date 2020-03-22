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
    ]
}
    ```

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
  

