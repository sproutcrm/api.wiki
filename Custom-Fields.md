## **Description:**
API Rest to send data and build a website widget using Custom Fields.

This solution  use a method that allows the following:

1. Check custom fields available in their account.
2. Define a custom field name and type.
3. Add custom fields.
4. Remove custom fields.
5. Send data to specific phone numbers.

## **Authentication**
Authentication fields required:

* #### **CID**
`String [Required]
Your Customer ID.`

* ### **SEC**
`String [Required]
Your Secret Key`

## **Request Params**

### **act**
`String [Required]
The action you are performing.`

 Action:
   * customfields

### **opt**
`String [Required]
Call the specific method on side the action you are performing.`

 Methods:
   * listfields
   * addfield
   * addvalues
   * removevalues

### **id**
`Int [Required]
The ID of the custom field. Max length 11 character int.`

### **name**
`String [Required]
The name of the new custom field to add. Max length 45 character string.`

### **type**
`String [Required]
The type of the new custom field to add. Types: select (0), checkbox (1) e input (2). Max length 8 character string.`

### **values**
`String [Required]
The values of the select or checkbox custom field. This values if a more that one, will be separete by comas. Max length 255 character string. Example: value1,value2,value3,...`

## **Examples Request:**

* ### **List Custom Fields:**
 
  Method: **GET**

  `https://gateway.textripple.com/api-v3/?act=customfields&opt=listfields`
 
  **Response**

  The response is returned as JSON with all custom fields.

  `{
    "status": "success",
    "code": "200",
    "description": "Ok",
    "data": {
        "19": {
            "field_id": 19,
            "field_name": "Dog's Name",
            "field_type": "text"
        },
        "860": {
            "field_id": 860,
            "field_name": "My new field",
            "field_type": "select",
            "value": [
                {
                    "id": 6854,
                    "field_value": "Option 2"
                },
                {
                    "id": 6855,
                    "field_value": "Option 3"
                }
            ]
        }
    }
}`


* ### **Add Custom Fields:**
 
  Method: **GET**

  `https://gateway.textripple.com/api-v3/?act=customfields&opt=addfield&name=My field&type=select`
 
  **Response**

  The response is returned as JSON with the custom field ID created.

  `{
    "status": "success",
    "code": "200",
    "description": "Ok",
    "field_id": "20"
}`


* ### **Add Custom Field Value:**
 
  Method: **GET**

  `https://gateway.textripple.com/api-v3/?act=customfields&opt=addvalues&id=20&values=value1,value2,value3`
 
  **Response**

  The response is returned as JSON with all values of the custom fields (select or checkbox).

  `{
    "status": "success",
    "code": "200",
    "description": "Ok",
    "data": {
        "id": [
            "23",
            "24",
            "25"
        ],
        "success": true
    }
}`

* ### **Remove Custom Field Value:**
 
  Method: **GET**

  `https://gateway.textripple.com/api-v3/?act=customfields&opt=removevalues&id=20`
 
  **Response**

  The response is returned as JSON with the confirmation that the value custom field has been deleted.

  `{
    "status": "success",
    "code": "200",
    "description": "Ok",
    "data": {
        "success": true
    }
}`