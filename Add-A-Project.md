Use this endpoint to add a new project.

- **URL**
	`/projects` 
	
- **Method:**
	`POST`
	
- **URL Params:**
	*N/A*
	
- **Data Params:**
	
  - **Required:** 

    `{ "title": [string] }`

- **Success Response:**
  - **Example:**
	 
    **Code:** 201
	 
    **Content:** `{ "id": 14 }`

- **Error Response:**
  - **Example:**
	
    **Code:** 422 Unprocessable Entity
	
    **Content:**  `{ "error": "Expected format: { title: <String> }. You're missing a 'title' property." }`
	
- **Sample Call:**
  - **Example:**
	```
	$.ajax({
	    url: "/projects",
        type : "POST",
        dataType: "json",
        data: { "title": "Home Decor" },
        success : function(response) {
            console.log(response);
        }
    });
	```