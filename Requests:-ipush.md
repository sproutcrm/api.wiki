# ipush()

#### Details
The ipush action allows you to assign certain datum to a phone number.


#### Request Parameters

##### act
    String [Required]
    The action you are performing.

##### key
    String [Required]
    Your account keyword.

##### phn
    String [Required]
    10 digit customer phone number.

##### firstname
    String [Optional]
    Max length 16 character string.

##### lastname
    String [Optional]
    Max length 21 character string.

##### email
    String [Optional]
    Max length 255 character string.

##### gender
    String [Optional]
    Max length 1 character string. Must be either m or f.

##### address
    String [Optional]
    Max length 100 character string.

##### city
    String [Optional]
    Max length 100 character string.

##### county
    String [Optional]
    Max length 100 character string.

##### state
    String [Optional]
    Max length 2 character string. Must be valid US state or province.

##### zipcode
    String [Optional]
    Max length 9 character string.

##### country
    String [Optional]
    Max length 2 character string. Must be valid country code.   

##### dob  
    String [Optional]
    Valid date string using the YYYY-MM-DD format.    

##### anniversary
    String [Optional]
    Valid date string using the YYYY-MM-DD format. 

##### source
    String [Optional] [Recommended]
    Valid name of an integration that is the source of the data. Example: biotrack, treez, cova, mjfreeway, leaflogix, korona, blaze, etc.

##### location_name
    String [Optional] [Recommended]
    The name of the location where the data comes from.

##### signature (just on POST request)
	String [Optional] [Recommended]
	A base64 encoded signature image file like:
	data:image/png;base64,aAaAaAAaAAaaaAaAAAaaaaAAAaa

##### wm_brand_id
    Integer [Optional]

##### wm_brand_name
    String [Optional]

#### Example GET Request 
We don't recommend using GET requests, but this is what it would look like.

    https://cid:sec@gateway.textripple.com/api-v3/?act=ipush&key=mykeyword&phn=8885550001&firstname=John&dob=1982-01-05&source=sprout&location_name=Texas%20Local%20B

#### Example POST Request 
Now we enable POST requests on **ipush** method with the same fields like GET request.
Send Data by **form-data**

- **act** = ipush
- **key** = mykeyword
- **phn** = 888555000
- **firstname** = John
- **dob** = 1982-01-05
- **source** = sprout
- **location_name** = Texas
- **signature** = data:image/png;base64,iVBORw0KGgoAAAANSUh


        https://cid:sec@gateway.textripple.com/api-v3/


#### Response
The response is returned as JSON string.


```json
{
    "status": "success",
    "code": "200",
    "description": "Ok",
    "details": "‪(XXX) XXX-XXXX‬ info was updated. And loyalty poitns was added to a new location created: Texas Local B",
    "notification_sended": true
}
```

***

## **iPush a Custom Field**

 To send data to a specific number, do the following:

  **API REST:**

  `https://gateway.textripple.com/api-v3/?act=ipush&key=mykeyword&phn=8885550001&24=26&24=27&24=29`

  Method: **GET**


 * ### **Input text (Single Input Value)**

   To send a string using the input "text", is necessary to sent the ID of custom field and the text.

   Example:
  
     `https://gateway.textripple.com/api-v3/?act=ipush&key=mykeyword&phn=8885550001&8=I confirm to accepted`

   #### **Params required**

     `Custom Field ID: 8`

     `Text to send: I confirm`


  * ### **Select or Checkbox (Drop-Down Menu / Multiple Select (Checkbox List))**

    To send data is necessary to sent the ID of custom field and the ID of the custom field value.

    Example:
  
      `https://gatetesta.simplismarter.com/api-v3/?act=ipush&key=mykeyword&phn=3189739014&24=26&24=27&24=29`

    #### **Params required**

      `Custom Field ID: 24`

      `Custom Field values ID: 26, 27, 29`


------------




 
