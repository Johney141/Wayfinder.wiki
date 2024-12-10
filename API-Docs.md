# API Docs
## Schema

![Wayfinder (1)](https://github.com/user-attachments/assets/250b2b32-21b2-4a57-b8a8-d0af166971ba)


## User Authentication/Authorization
### Authorization 
All endpoints that require authentication for an organization and the current user does not have the correct role(s) or permission(s) for that organization.
* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

	```json
    {
      "message": "Forbidden"
    }
    ```
## Articles
### Search articles of an Organization
* Require proper authorization: true
* Request
  * Method: GET
  * URL: /api/articles/:orgId/search 
  * Query Parameters: 
	  * 'q': string, search string
	  * 'page': integer, minimum: 1, maximum: 10,  default: 1
	  * 'size': integer, minimum 1, maximum: 20, default: 20
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	"Articles":[
		{
			"id": 1,
			"title": "How do I write API's?",
			"body": "How do you make a readme",
			"createdAt": "2021-11-19 20:39:36",
			"updatedAt": "2021-11-20 10:06:40",
			"Organization" {
				"name": "Example Org"
			}
			"Author": {
				"username": "testUser"
			}
		},
		{
			"id": 1,
			"title": "Example Procedure",
			"body": "This is an example procedure",
			"createdAt": "2021-11-19 20:39:36",
			"updatedAt": "2021-11-20 10:06:40",
			"Organization" {
				"name": "Example Org"
			}
			"Author": {
				"username": "testUser"
			}
		}
	]
    }


    ```
### Get recent Articles of an Organization
* Require proper authorization: true
* Request
  * Method: GET
  * URL: /api/articles/:orgId/recent
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
		"Articles":[
			{
				"id": 1,
				"title": "How do I write API's?",
				"body": "How do you make a readme",
				"createdAt": "2021-11-19 20:39:36",
				"updatedAt": "2021-11-20 10:06:40",
				"Organization" {
					"name": "Example Org"
				}
				"Author": {
					"username": "testUser"
				}
			},
			{
				"id": 1,
				"title": "Example Procedure",
				"body": "This is an example procedure",
				"createdAt": "2021-11-19 20:39:36",
				"updatedAt": "2021-11-20 10:06:40",
				"Organization" {
					"name": "Example Org"
				}
				"Author": {
					"username": "testUser"
				}
			}
		]
    }
    ```
### Get an Article's details from an Id
* Require proper authorization: true
* Request
  * Method: GET
  * URL: /api/articles/:orgId/:articleId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
	{
		"id": 1,
		"title": "How do I write API's?",
		"body": "How do you make a readme",
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-20 10:06:40",
		"Organization" {
			"name": "Example Org"
		}
		"Author": {
			"firstName": "User",
			"lastName": "Name"
		},
		"Comments" : [
			{
				"id": 1,
				"comment": "This was useful",
				"User": {
					"firstName": "User2",
					"lastName": "Name"
				}
			},
			{
				"id": 1,
				"comment": "This needs an update",
				"User": {
					"firstName": "User2",
					"lastName": "Name"
				}
			}
		]
	}    
	```
### Create a Article for an Organization 
* Require proper authorization: true
* Request
  * Method: POST
  * URL: /api/articles/:orgId
  * Body:     
 ```json
   {
	"title": "New Article" 
	"body": "This is the new procedure"
   }
  ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
		"id": 1,
		"title": "New Article",
		"body": "This is the new procedure",
		"userId": 1
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-20 10:06:40"
    }
    ```
* Body Validation Errors
	* Status Code: 400
	* Headers: 
		* * Content-Type: application/json
	* Body: 
	```json
	{
		"message: "Bad Request",
		"errors"  {
			"title": "Title  is required" 
			"body": "Body must be at least 30 characters long"
		}
	}
	 ```
### Update an Article 
* Require proper authorization: true
* Request
  * Method: PUT
  * URL: /api/articles/:orgId/:articleId
  * Body:     
    ```json
    {
		"title": "New Article",
		"body": "This is the new procedure"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
		"id": 1,
		"title": "New Article",
		"body": "This is the new procedure",
		"userId": 1
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-20 10:06:40"
    }
    ```
* Body Validation Errors
	* Status Code: 400
	* Headers: 
		* * Content-Type: application/json
	* Body: 
	```json
	{
		"message: "Bad Request",
		"errors"  {
			"title": "Title  is required" 
			"body": "Body must be at least 30 characters long"
		}
	}
	```
* Error response: Couldn't find a Article with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Article couldn't be found"
    }
    ```
### Delete  a Article 
* Require proper authorization: true
* Request
  * Method: DELETE
  * URL: /api/articles/:orgId/:articleId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```
 * Error response: Couldn't find a Article with the specified id
	  * Status Code: 404
	  * Headers:
	    * Content-Type: application/json
	  * Body:

		  ```json
	    {
	      "message": "Article couldn't be found"
	    }
		   ```
## Comments 
### Create a Comment 
* Require proper authorization: true
* Request
  * Method: PUT
  * URL: /api/comments/:orgId/:articleId
  * Body:     
    ```json
    {
		"comment": "This is an new comment"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
		"id": 1,
		"comment": "This is an new comment",
		"userId": 1,
		"articleId", 1
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-20 10:06:40"
    }
    ```
* Body Validation Errors
	* Status Code: 400
	* Headers: 
		* * Content-Type: application/json
	* Body: 
	```json
	{
		"message: "Bad Request",
		"errors"  {
			"comment": "Comment is required" 
			}
	}
	```

### Update a Comment 
* Require proper authorization: true
* Request
  * Method: PUT
  * URL: /api/comments/:commentId
  * Body:     
    ```json
    {
		"comment": "This is an updated comment"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
		"id": 1,
		"comment": "This is an updated comment",
		"userId": 1,
		"articleId", 1
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-20 10:06:40"
    }
    ```
* Body Validation Errors
	* Status Code: 400
	* Headers: 
		* * Content-Type: application/json
	* Body: 
	```json
	{
		"message: "Bad Request",
		"errors"  {
			"comment": "Comment is required" 
			}
	}
	```
* Error response: Couldn't find a Comment with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Comment couldn't be found"
    }
    ```
### Delete  a Comment
* Require proper authorization: true
* Request
  * Method: DELETE
  * URL:  /api/comments/:commentId
  * Body: none
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```
 * Error response: Couldn't find a Comment with the specified id
	  * Status Code: 404
	  * Headers:
	    * Content-Type: application/json
	  * Body:

		  ```json
	    {
	      "message": "Comment couldn't be found"
	    }
		   ```
## Bookmarks
### Get the current User's Bookmarks
* Require proper authorization: true
* Request
  * Method: GET
  * URL: /api/bookmarks/:orgId/current
  * Body: none 
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    
	 "Bookmarks": [
		 {
			"id": 1,
			"userId": 1,
			"Article": {
				"id": 1,
				"title": "Example Title"
			}
			"createdAt": "2021-11-19 20:39:36",
			"updatedAt": "2021-11-20 10:06:40"
	    },
	    
	]
    ```
### Create a new bookmark
* Require proper authorization: true
* Request
  * Method: POST
  * URL: /api/bookmarks/:orgId/:articleId
  * Body: none 
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
	{
		"id": 1,
		"userId": 1,
		"Article": {
			"id": 1,
			"title": "Example Title"
		}
		"createdAt": "2021-11-19 20:39:36",
		"updatedAt": "2021-11-20 10:06:40"
    }
    ```
### Delete a bookmark
* Require proper authorization: true
* Request
  * Method: DELETE
  * URL: /api/bookmarks/:orgId/:bookmarkId
  * Body: none 
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	    "message": "Successfully Deleted",
		"Article": {
			"id": 1,
			"userId": 1,
			"articleId": 1,
			"createdAt": "2021-11-19 20:39:36",
			"updatedAt": "2021-11-20 10:06:40"
	    }
    }
    ```