**GetInfections**
----
  Возвращает список всех инфекций.

* **URL**

  /GetInfections

* **Method:**

  `GET`
  
*  **URL Params**

  None

* **Data Params**

  None

* **Success Response:**

  * **Code:** 200 <br />
    **Content:** 
```javascript
{
    [{
            id: 1,
            name: "столбняк",
            sortOrder: 1
        }, {
            id: 2,
            name: "дифтерия",
            sortOrder: 2
        }
    ]
}
```
 
* **Error Response:**

  * **Code:** 404 NOT FOUND <br />
    **Content:** `{ error : "Endpoint does not exist" }`

* **Sample Call:**

  ```javascript
    $.ajax({
      url: "/GetInfections",
      dataType: "json",
      type : "GET",
      success : function(r) {
        console.log(r);
      }
    });
  ```