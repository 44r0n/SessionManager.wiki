### Validate Token

Validates a given token.

*   **URL**

      /Token/isValid

*   **Method:**

      `POST`

*   **URL Params**

      None

*   **Data Params**

      None

*   **Headers**

      `"Authorization":"eyJhbGciOiJIUzUxMiIsInR5cCI6IkpXVCJ9.eyJpZCI6ImQxZmY1MDE4LTgyYjgtMTFlNy1hMGQ1LTAyNDJhYzExMDAwMiJ9.vwm1JhqfPhI6Vj-A4BubhaGyrSpGSKYQ246JSPQqd6lZBrkpuDrpYem79baUJPQDXoduw14j6x26KkK8wprzTg"`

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
        url: "/Token/isValid",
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
      		"Error": -7,
      		"Description": "The token is invalid"
      	}
      }
      ~~~

*   **Sample Call:**
    ~~~javascript
      $.ajax({
        url: "/Token/isValid",
        dataType: "json",
        type : "POST",
        404 : function(r) {
          console.log(r);
        }
      });
    ~~~  

OR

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
        url: "/Token/isValid",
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
        url: "/Token/isValid",
        dataType: "json",
        type : "POST",
        500 : function(r) {
          console.log(r);
        }
      });
    ~~~
