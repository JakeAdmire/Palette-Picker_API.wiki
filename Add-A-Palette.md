Use this endpoint to add a new project.

- **URL**
	`/palettes` 
	
- **Method:**
	`POST`
	
- **URL Params:**
	*N/A*
	
- **Data Params:**
	- **Example:** 

	```
	{ 
	  "name": [string], 
	  "color1": [string], 
	  "color2": [string], 
	  "color3": [string], 
	  "color4": [string], 
	  "color5": [string] 
	}
	```

- **Success Response:**
  - **Example:**
	 
    **Code:** 201
	 
    **Content:** `{ "id": 14 }`

- **Error Response:**
  - **Example:**
	
    **Code:** 422 Unprocessable Entity
	
    **Content:**  

    ```
    { "error": "Expected format: { 
      name: <String>, 
      color1: <String>, 
      color2: <String>, 
      color3: <String>, 
      color4: <String>, 
      color5: <String>
      }, You're missing a 'color2' property." 
    }`
	
- **Sample Call:**
	- **Example:**
	```
	$.ajax({
	    url: "/palettes",
        type : "POST",
        dataType: "json",
        data: { 
	      "name": "Pink Puke",
	      "color1": "pistachio", 
	      "color2": "chateau green", 
	      "color3": "fuschia pink", 
	      "color4": "royal purple", 
	      "color5": "blood red", 
	    },
        success : function(response) {
            console.log(response);
        }
    });
	```