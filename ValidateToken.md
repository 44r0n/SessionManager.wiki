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
        url: "/Register",
        dataType: "json",
        type : "POST",
        204 : function(r) {
          console.log(r);
        }
      });
    ~~~  
    
