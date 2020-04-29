# the github Premium API documentation

The base part of the URI path for the API is `/githubPremium`

The following sections describe each API endpoint.

## Authorization

Logs an user
```http
PUT /login
```
- Request:
  - Headers:
   - Authorization : Basic (coded base64 username:password)

- Response:
  - status : 303
  - Headers:
   - Location : /projects
- errors 401, see commom error section
---

Registers and logs a user in

```http
PUT /register
```
- Request:
  - Headers:
   - Authorization : Basic (coded base64 username:password)

- Response:
  - status : 303
  - Headers:
   - Location : /projects
- errors 401, see commom error section





---
Retrieves all projects

```http
GET/projects?page=PageNumber&size=SizeNumber
```
- Request:
  - Content-Type: application/json
  - Query Parameters:
    - page: the page of the result
    - size: the number of elements to be shown by page
  - Body:

```json
 [
    {
        "properties": {
            "id": "project1 id",
            "name": "project name",
            "description": "project description"
        },
        "entities": [
            {
                "class": "Issues",
                "rel": "This project's issues",
                "href": "/githubPremium/projects/project1 id/issues"
            },
            {
                "class": "Labels",
                "rel": "This project's labels",
                "href": "/githubPremium/projects/project1 id/labels"
            }
        ],
        "actions": [
            {
                "name": "edit-project",
                "method": "PUT",
                "href": "/githubPremium/projects/project1 id"
            },
            {
                "name": "delete-project",
                "method": "DELETE",
                "href": "/githubPremium/projects/project1 id"
            },
            {
                "name": "get-project",
                "method": "GET",
                "href": "/githubPremium/projects/project1 id"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/project1 id"
            },
{
        "properties": {
            "id": "project2 id",
            "name": "project name",
            "description": "project description"
        },
        "entities": [
            {
                "class": "Issues",
                "rel": "This project's issues",
                "href": "/githubPremium/projects/project2 id/issues"
            },
            {
                "class": "Labels",
                "rel": "This project's labels",
                "href": "/githubPremium/projects/project2 id/labels"
            }
        ],
        "actions": [
            {
                "name": "edit-project",
                "method": "PUT",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "delete-project",
                "method": "DELETE",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "get-project",
                "method": "GET",
                "href": "/githubPremium/projects/project2 id"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/project2 id"
            }
        ]
    }
]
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
  - errors : 403

---
Retrieves all issues from a given project

```http
GET/projects/projectID/issues?page=PageNumber&size=SizeNumber
```
- Request:
  - Content-Type: application/json
  - Query Parameters:
    - page: the page of the result
    - size: the number of elements to be shown by page
  - Body: none



- Response:
  - Success:
    - Status code: 200
    - Headers:
      - Location: `/githubPremium/project/:id`
    - Content-Type: application/json
    - Body example: none
 
 ```json
 [
    {
        "properties": {
            "id": "project1 id",
            "name": "project name",
            "description": "project description"
        },
        "entities": [
            {
                "class": "Issues",
                "rel": "This project's issues",
                "href": "/githubPremium/projects/project1 id/issues"
            },
            {
                "class": "Labels",
                "rel": "This project's labels",
                "href": "/githubPremium/projects/project1 id/labels"
            }
        ],
        "actions": [
            {
                "name": "edit-project",
                "method": "PUT",
                "href": "/githubPremium/projects/project1 id"
            },
            {
                "name": "delete-project",
                "method": "DELETE",
                "href": "/githubPremium/projects/project1 id"
            },
            {
                "name": "get-project",
                "method": "GET",
                "href": "/githubPremium/projects/project1 id"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/project1 id"
            },
{
        "properties": {
            "id": "project2 id",
            "name": "project name",
            "description": "project description"
        },
        "entities": [
            {
                "class": "Issues",
                "rel": "This project's issues",
                "href": "/githubPremium/projects/project2 id/issues"
            },
            {
                "class": "Labels",
                "rel": "This project's labels",
                "href": "/githubPremium/projects/project2 id/labels"
            }
        ],
        "actions": [
            {
                "name": "edit-project",
                "method": "PUT",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "delete-project",
                "method": "DELETE",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "get-project",
                "method": "GET",
                "href": "/githubPremium/projects/project2 id"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/project2 id"
            }
        ]
    }
]
```
 - error: 403
---
Retrieves all Comments from an issue

```http
GET/projects/projectID/issues/issueId/comments?page=PageNumber&size=SizeNumber
```
- Request:
  - Content-Type: application/json
  - Query Parameters:
    - page: the page of the result
    - size: the number of elements to be shown by page
  - Body: none



- Response:
  - Success:
    - Status code: 200
    - Headers:
      - Location: `/githubPremium/project/:id`
    - Content-Type: application/json
    - Body example: none
 
 ```json
 [
    {
        "properties": {
            "value": "comment",
            "id": "commentId",
            "date": "04/02/2020 04 03"
        },
        "actions": [
            {
                "name": "delete-comment",
                "method": "DELETE",
                "href": "/githubPremium/projects/projectId/issues/issueId/comments/commentId"
            },
            {
                "name": "get-comment",
                "method": "GET",
               "href": "/githubPremium/projects/projectId/issues/issueId/comments/commentId"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/projectId/issues/issueId/comments/commentId"
            }
        ]
    },
    {
        "properties": {
            "value": "teste",
            "id": "commentId2",
            "date": "04/02/2020 04 03"
        },
        "actions": [
            {
                "name": "delete-comment",
                "method": "DELETE",
                "href": "/githubPremium/projects/projectId/issues/issueId/comments/commentId2"
            },
            {
                "name": "get-comment",
                "method": "GET",
                "href": "/githubPremium/projects/projectId/issues/issueId/comments/commentId2"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/projectId/issues/issueId/comments/commentId2"
            }
        ]
    }
        ]
    }
]
```
 - error : 403
---

Insert a project

```http
POST /projects
```

- Request:
  - Content-Type: application/json
  - Body:

```json
 {
	"name": "Project Name",
	"description" :  "Project Description"
	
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
        "properties": {
            "id": "project2 id",
            "name": "project name",
            "description": "project description"
        },
        "entities": [
            {
                "class": "Issues",
                "rel": "This project's issues",
                "href": "/githubPremium/projects/project2 id/issues"
            },
            {
                "class": "Labels",
                "rel": "This project's labels",
                "href": "/githubPremium/projects/project2 id/labels"
            }
        ],
        "actions": [
            {
                "name": "edit-project",
                "method": "PUT",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "delete-project",
                "method": "DELETE",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "get-project",
                "method": "GET",
                "href": "/githubPremium/projects/project2 id"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/project2 id"
            }
    ```
- Errors:
    - 400 and 403 (see Common Error Handling section)

---

## Get a Project

```http
GET /projects/:id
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
        "properties": {
            "id": "project2 id",
            "name": "project name",
            "description": "project description"
        },
        "entities": [
            {
                "class": "Issues",
                "rel": "This project's issues",
                "href": "/githubPremium/projects/project2 id/issues"
            },
            {
                "class": "Labels",
                "rel": "This project's labels",
                "href": "/githubPremium/projects/project2 id/labels"
            }
        ],
        "actions": [
            {
                "name": "edit-project",
                "method": "PUT",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "delete-project",
                "method": "DELETE",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "get-project",
                "method": "GET",
                "href": "/githubPremium/projects/project2 id"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/project2 id"
            }


- Errors:
    - 400, 403 and 404 (see Common Error Handling section)

---

## Update a Group

```http
PUT /projects/:id
```

- Request:
  - Path parameters:
    - id - The Project identifier
  - Content-Type: application/json
  - Body:

```json
    {
	"name":  "new Name"
	, 
	"description": "new Description"
}

```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      {
        "properties": {
            "id": "project2 id",
            "name": "project name",
            "description": "project description"
        },
        "entities": [
            {
                "class": "Issues",
                "rel": "This project's issues",
                "href": "/githubPremium/projects/project2 id/issues"
            },
            {
                "class": "Labels",
                "rel": "This project's labels",
                "href": "/githubPremium/projects/project2 id/labels"
            }
        ],
        "actions": [
            {
                "name": "edit-project",
                "method": "PUT",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "delete-project",
                "method": "DELETE",
                "href": "/githubPremium/projects/project2 id"
            },
            {
                "name": "get-project",
                "method": "GET",
                "href": "/githubPremium/projects/project2 id"
            }
        ],
        "links": [
            {
                "rel": "self",
                "href": "/githubPremium/projects/project2 id"
            }
    ```

  - Errors:
    - 400 , 403 and 404 (see Common Error Handling section)

---

## Delete a Project

```http
DELETE /projects/:id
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
    "details": {
        "class": "[project]",
        "description": "Project 568302e2-f893-4c6c-8534-d820b4263b62 successfully deleted"
    },
    "links": [
        {
            "rel": "all-projects",
            "href": "/githubPremium/projects"
        }
    ]
}
    ```

  - Errors:
    - 403 and 404 (see Common Error Handling section)
 
---
 
## Associate one or more Labels with a Project

```http
PUT /projects/:id/labels
```

- Request:
  - Path parameters:
    - id - The Project identifier
  - Content-Type: application/json
  - Body: 
     ```json
     [
	 "Label1",
	 "Label2", 
	 "Label3"
    ]
    ```

- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:
 
    ```json
      [
    {
        "properties": {
            "identifier": "Label1"
        },
        "actions": [
            {
                "name": "delete-project-allowedlabel",
                "method": "DELETE",
                "href": "/githubPremium/projects/3779a41b-7920-4f9c-b3aa-75d9302a1abe/labels/Label1"
            }
        ]
    },
    {
        "properties": {
            "identifier": "Label2"
        },
        "actions": [
            {
                "name": "delete-project-allowedlabel",
                "method": "DELETE",
                "href": "/githubPremium/projects/3779a41b-7920-4f9c-b3aa-75d9302a1abe/labels/Label2"
            
        ]
    },
    {
        "properties": {
            "identifier": "Label3"
        },
        "actions": [
            {
                "name": "delete-project-allowedlabel",
                "method": "DELETE",
                "href": "/githubPremium/projects/3779a41b-7920-4f9c-b3aa-75d9302a1abe/labels/Label3"
            }
        ]
    }
]
    ```

  - Errors:
    - 403 and 404 (see Common Error Handling section)
---

 ## Remove a Label from a Project

```http
DELETE projects/:id/labels/:label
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
    "details": {
        "class": "[label]",
        "description": "Label v from from project project id successfully deleted"
    },
    "links": [
        {
            "rel": "project",
            "href": "/githubPremium/projects/project id"
        }
    ]
}
    ```

  - Errors:
    - 404 (see Common Error Handling section)
---

## Associate Issue with a Project

```http
POST /projects/:id/issues
```

- Request:
  - Path parameters:
    - id - The Project identifier
  - Content-Type: application/json
  - Body: 
     ```json
    {
	"name" : "name"
     }
    ```

- Response:
  - Success:
    - Status code: 201
    - Content-Type: application/json
    - Body example:
 
    ```json
     {
    "properties": {
        "id": issue ID,
        "name": "name",
        "state": "OPEN",
        "allowed labels": ""
    },
    "entities": [
        {
            "class": "Comments",
            "rel": "Comments on this issue",
            "href": "/githubPremium/projects/project id/issues/issue id/comments"
        },
        {
            "class": "Labels",
            "rel": "This issues's labels",
            "href": "/githubPremium/projects/project id/issues/issue id/labels"
        }
    ],
    "actions": [
        {
            "name": "edit-issue",
            "method": "PUT",
            "href": "/githubPremium/projects/project id/issues/issue id"
        },
        {
            "name": "delete-issue",
            "method": "DELETE",
            "href": "/githubPremium/projects/project id/issues/issue id"
        },
        {
            "name": "get-issue",
            "method": "GET",
            "href": "/githubPremium/projects/project id/issues/issue id"

        }
    ],
    "links": [
        {
            "rel": "self",
            "href": "/githubPremium/projects/project id/issues/issue id"
        }
    ]
}
    ```

  - Errors:
    - 400 and 403 and 404 (see Common Error Handling section)
---

## Remove an Issue from a Project

```http
DELETE /projects/:id/issues/:issueId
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
    "details": {
        "class": "[issue]",
        "description": "Issue id from project project id successfully deleted"
    },
    "links": [
        {
            "rel": "project",
            "href": "/githubPremium/projects/project id"
        }
    ]
}
    ```

  - Errors:
    - 403 and 404 (see Common Error Handling section)



---
## Get an Issue

```http
GET /projects/:id/issues/:issueId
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
    "properties": {
        "id": issue ID,
        "name": "name",
        "state": "OPEN",
        "allowed labels": ""
    },
    "entities": [
        {
            "class": "Comments",
            "rel": "Comments on this issue",
            "href": "/githubPremium/projects/project id/issues/issue id/comments"
        },
        {
            "class": "Labels",
            "rel": "This issues's labels",
            "href": "/githubPremium/projects/project id/issues/issue id/labels"
        }
    ],
    "actions": [
        {
            "name": "edit-issue",
            "method": "PUT",
            "href": "/githubPremium/projects/project id/issues/issue id"
        },
        {
            "name": "delete-issue",
            "method": "DELETE",
            "href": "/githubPremium/projects/project id/issues/issue id"
        },
        {
            "name": "get-issue",
            "method": "GET",
            "href": "/githubPremium/projects/project id/issues/issue id"

        }
    ],
    "links": [
        {
            "rel": "self",
            "href": "/githubPremium/projects/project id/issues/issue id"
        }
    ]
}
```


- Errors:
    - 400, 403 and 404 (see Common Error Handling section)

---

## Update an Issue

```http
PUT projects/:id/issues/:issueId
```

- Request:
  - Path parameters:
    - id - The Project identifier
    - issueId - The issue identifier
  - Content-Type: application/json
  - Body:

```json
    {
	"name" : "new Name",
        "state" : STATE
        // This parameters are optional but at least one is required 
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
    - 400, 403 and 404 (see Common Error Handling section)

---

## Associate a Label with an Issue

```http
PUT /projects/:id/issues/:issueId/labels/:label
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
    "properties": {
        "identifier": "new Label"
    },
    "actions": [
        {
            "name": "delete-issue-label",
            "method": "DELETE",
            "href": "/githubPremium/projects/project id/issues/issue id/labels/new Label"
        }
    ]
}
    ```

  - Errors:
    - 403, 404 (see Common Error Handling section)
---

## Remove a Label from an Issue

```http
DELETE /projects/:id/issues/:issueId/labels/:label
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
    "details": {
        "class": "[label]",
        "description": "Label from the issue issue id successfully deleted"
    },
    "links": [
        {
            "rel": "issue",
            "href": "/githubPremium/projects/project id/issues/issue id"
        }
    ]
}
    ```

  - Errors:
    - 403, 404 (see Common Error Handling section)

---

## Associate a comment with an Issue

```http
PUT /projects/:id/issues/:issueId/comments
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
    "properties": {
        "value": "Comment added",
        "id": "comment id",
        "date": "16/04/2020 18 17"
    },
    "actions": [
        {
            "name": "delete-comment",
            "method": "DELETE",
            "href": "/githubPremium/projects/project id/issues/issue id/comments/comment id"
        },
        {
            "name": "get-comment",
            "method": "GET",
            "href": "/githubPremium/projects/project id/issues/issue id/comments/comment id"
        }
    ],
    "links": [
        {
            "rel": "self",
            "href": "/githubPremium/projects/project id/issues/issue id/comments/comment id"
        }
    ]
}
    ```

  - Errors:
    - 403, 404 (see Common Error Handling section)
---

## Remove a comment from an Issue

```http
DELETE /projects/:id/issues/:issueId/comments/:commentId
```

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
    "details": {
        "class": "[comment]",
        "description": "Comment comment id from issue issue id successfully deleted"
    },
    "links": [
        {
            "rel": "issue",
            "href": "/githubPremium/projects/comment id/issues/issue id"
        }
    ]
}
    ```

  - Errors:
    - 403, 404 (see Common Error Handling section)

---

## Get a Comment

```http
GET /projects/:id/issues/:issueId/comments/:commentId
```

- Request:
 - Path parameters:
    - id - The Project identifier
    - issueId - The issue identifier
    - commentId - the comment to remove
 - Body: none
- Response:
  - Success:
    - Status code: 200
    - Content-Type: application/json
    - Body example:

    ```json
     {
    "properties": {
        "value": "Comment",
        "id": "comment id",
        "date": "16/04/2020 18 17"
    },
    "actions": [
        {
            "name": "delete-comment",
            "method": "DELETE",
            "href": "/githubPremium/projects/project id/issues/issue id/comments/comment id"
        },
        {
            "name": "get-comment",
            "method": "GET",
            "href": "/githubPremium/projects/project id/issues/issue id/comments/comment id"
        }
    ],
    "links": [
        {
            "rel": "self",
            "href": "/githubPremium/projects/project id/issues/issue id/comments/comment id"
        }
    ]
}
     ```


- Errors:
    - 400, 403 and 404 (see Common Error Handling section)

---
## Common Error Handling

This section describes the error handling that is done in every endpoint that produces these erros. This is presented in a separate section to avoid repeating these descriptions wherever it applies.

Every error response has an `application/json` body with the content described for each error.

### 400 - Bad request

Every time the request contains a URI with and invalid QueryString or a Body with invalid Json content for that specific request, the response has a 400 status code with the following sample body:

- Body:

```json
      {
    "timestamp": "timestamp",
    "status": 400,
    "error": "Bad Request",
    "message": "message with the error"
     }
```

### 403 - Unauthorized

Every time the user tries accessing a resource that does not belong to him.

- Body:

```json
    {
    "timestamp": 1587058710571,
    "status": 403,
    "error": "Forbidden",
    "message": "You're not authorized to access this resource.",
    "path": "resource to which the user does not have access"
}
```


### 404 - Not found

Every time the request contains a URI for a resource not managed by the API, the response has a 404 status code with the following sample body.

- Body:

  ```json
     {
    "type": "https://github.com/josecoelh/DAW-1920v-LI61D-G13/wiki",
    "title": "Not Found",
    "detail": "Resource not found",
    "status": 404,
    "location": resource that was attempted to be accessed"
}
  ```



