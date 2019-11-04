Use this endpoint to request all or a specified palette.

- **URL**
	`/palettes` **or** `/palettes/:id`
	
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
	    "name": "House Decor",
	    "id": 14,
	    "project_id": 1,
	    "color1": "pistachio", 
	    "color2": "chateau green", 
	    "color3": "fuschia pink", 
	    "color4": "royal purple", 
	    "color5": "blood red", 
	    "created_at": "2019-05-08 13:43:54.278753-06",  
	    "updated_at": "2019-05-08 13:43:54.278753-06", 
	   },
	...
	]
	```
- **Error Response:**
  - **Example:**
	
    **Code:** 404 NOT FOUND
	
    **Content:**  `{ "error": "Could not find a palette with id 14" }`
	
- **Sample Call:**
  - **Example:**
	```
	$.ajax({
	    url: "/palettes",
        type : "GET",
        success : function(response) {
            console.log(response);
        }
    });
	```
  - **OR:**
	```
	$.ajax({
	    url: "/palettes/14",
        type : "GET",
        success : function(response) {
            console.log(response);
        }
    });
	```