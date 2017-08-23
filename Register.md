### Register User

Registers a json given user.

*   **URL**

    /Register

*   **Method:**

    `POST`

*   **URL Params**

    None

*   **Data Params**

    ~~~json
    {
    	"username":"Bob Smith",
    	"email":"mail@mail.com",
    	"password":"secretPassword"
    }
    ~~~

*   **Success Response:**

*   **Code:** 201 CREATED<br />
      **Content:**
      ~~~json
      {
      	"Response": {
      		"Status": 201,
      		"Error": 1,
      		"Description": ""
      	}
      }
      ~~~

*   **Error Response:**

*   **Code:** 409 CONFLICT <br />
    **Content:**
    ~~~json
    {
    	"Response": {
    		"Status": 409,
    		"Error": -2,
    		"Description": "Repeated UserName"
    	}
    }
    ~~~

*   **Sample Call:**

    ~~~javascript
      $.ajax({
        url: "/Register",
        dataType: "json",
        type : "POST",
        201 : function(r) {
          console.log(r);
        }
      });
    ~~~
    
