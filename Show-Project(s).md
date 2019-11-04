Use this endpoint to request all or a specified project.

- **URL**
	`/projects` **or** `/projects/:id` **or** `/projects/:id/palettes`
	
- **Method:**
	`GET`
	
- **URL Params:**
	- **Required:**
	*N/A*
	
	- **Optional:**
	`id=[integer]`
	
- **Data Params:**
	*N/A*

- **Success Response:**
  - **Example:**

    **Code:** 200

    **Content:** 
	```
	[
	  {
	    "id": 14,
	    "title: "House Decor",
	    "created_at": "2019-05-08 13:43:54.276527-06",
	    "updated_at": "2019-05-08 13:43:54.276527-06"
	  },
	...
	]
	```
- **Error Response:**
  - **Example:**

    **Code:** 404 NOT FOUND
	
    **Content:**  `{ "error": "Could not find a project with id 14" }`
  - **OR:**
		
    **Code:** 404 NOT FOUND
		
    **Content:** `{ "error": "Could not find palettes with project id 14" }`
- **Sample Call:**
	- **Example:**
	```
	$.ajax({
	    url: "/projects",
        type : "GET",
        success : function(response) {
            console.log(response);
        }
    });
	```
	- **OR:**
	```
	$.ajax({
	    url: "/projects/14",
        type : "GET",
        success : function(response) {
            console.log(response);
        }
    });
	```
	- **OR:**
	```
	$.ajax({
	    url: "/projects/14/palettes",
        type : "GET",
        success : function(response) {
            console.log(response);
        }
    });
	```