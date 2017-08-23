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
