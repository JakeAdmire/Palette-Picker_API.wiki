Use this endpoint to remove an existing palette.

- **URL**
	`/palettes/:id` 
	
- **Method:** `DELETE`
	
- **URL Params:**
  - **Required:** `id=[integer]`
	
- **Data Params:**
  
  *N/A*

- **Success Response:**
  - **Example:**
	 
    **Code:** 204

    **Content:** *N/A*

- **Error Response:**
  - **Example:**

    **Code:** 404 NOT FOUND
	
    **Content:**  `{ "error": "Could not find a palette with id 14" }`
	
- **Sample Call:**
  - **Example:**
    ```
    $.ajax({
      url: "/palettes/14",
      type : "DELETE",
      success : function(response) {
        console.log(response);
      }
    });
    ```