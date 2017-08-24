### Logout User

  Logs out with a json given user

*   **URL**

      /Logout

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

    *   **Code:** 200 NO CONTENT<br />
        **Content:**
          ~~~json
          {
          	"Response": {
          		"Status": 200,
          		"Error": 1,
          		"Description": ""
          	}
          }
          ~~~

*   **Sample Call:**
    ~~~javascript
      $.ajax({
        url: "/Register",
        dataType: "json",
        type : "POST",
        200 : function(r) {
          console.log(r);
        }
      });
    ~~~

*   **Error Response:**

*   **Code:** 400 BAD REQUEST <br />
    **Content:**
      ~~~json
      {
      	"Response": {
      		"Status": 400,
      		"Error": -6,
      		"Description": "No token was provided"
      	}
      }
      ~~~

*   **Sample Call:**
    ~~~javascript
      $.ajax({
        url: "/Logout",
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
        url: "/Logout",
        dataType: "json",
        type : "POST",
        500 : function(r) {
          console.log(r);
        }
      });
    ~~~
