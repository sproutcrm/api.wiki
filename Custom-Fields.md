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

* ##### **CID**
    String [Required]
    Your Customer ID.

* ### **SEC**
`String [Required]
Your Secret Key`

## **Request Params**

### **act**
`String [Required]
The action you are performing.`

### **opt**
`String [Required]
***

Call the specific method on side the action you are performing.`

### **name**
`String [Required]
The name of the new custom field to add. Max length 45 character string.`

### **type**
`Tinyint [Required]
The type (Select -> 0, Checkbox -> 1, Input -> 2) of the new custom field to add. Max length 2 character tinyint.`
