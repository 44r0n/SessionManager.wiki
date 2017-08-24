### Login User

  Logs in with a json given user

*   **URL**

      /Login

*   **Method:**

      `POST`

*   **URL Params**

      None

*   **Data Params**

      ~~~json
      {
    	"username":"Bob Smith",
    	"password":"secretPassword"
      }
      ~~~

*   **Success Response:**

    *   **Code:** 200 OK<br />
        **Content:**
        ~~~json
        {
        	"Response": {
        		"Status": 200,
        		"Token": "eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjJlZjM5NjQ0LTg1YjYtMTFlNy04Y2Q1LTAyNDJhYzExMDAwMiJ9.87Ok320Qdj6JQ_xS5cBngc1VcL2yuPvUnCSfYgv5qrEI1FBbcCHnoUdUtBGn3pCk0qYD_cWljaNnprHLwOPkKQ",
        		"Error": 1
        	}
        }
        ~~~

*   **Sample Call:**
    ~~~javascript
      $.ajax({
        url: "/Login",
        dataType: "json",
        type : "POST",
        200 : function(r) {
          console.log(r);
        }
      });
    ~~~

*   **Error Response:**

*   **Code:** 404 NOT FOUND <br />
    **Content:**
      ~~~json
      {
      	"Response": {
      		"Status": 404,
      		"Error": -8,
      		"Description": "User not found"
      	}
      }
      ~~~

*   **Sample Call:**
    ~~~javascript
      $.ajax({
        url: "/Login",
        dataType: "json",
        type : "POST",
        400 : function(r) {
          console.log(r);
        }
      });
    ~~~

OR

*   **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:**
      ~~~json
      {
      	"Response": {
      		"Status": 500,
      		"Error": -4,
      		"Description": "There was an error with the database"
      	}
      }
      ~~~

*   **Sample Call:**
    ~~~javascript
      $.ajax({
        url: "/Login",
        dataType: "json",
        type : "POST",
        500 : function(r) {
          console.log(r);
        }
      });
    ~~~

OR

*   **Code:** 500 INTERNAL SERVER ERROR <br />
    **Content:**
    ~~~json
    {
    	"Response": {
    		"Status": 500,
    		"Error": -5,
    		"Description": "Failed decoding json"
    	}
    }
    ~~~

*   **Sample Call:**

    ~~~javascript
      $.ajax({
        url: "/Login",
        dataType: "json",
        type : "POST",
        500 : function(r) {
          console.log(r);
        }
      });
    ~~~
