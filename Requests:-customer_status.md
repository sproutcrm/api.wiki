customer_status()

**Details This action allows you update the status of the contact.**

**Request Parameters**
#####act String [Required] The action you are performing.

#####keyword String [Required] Your account keyword.

#####phn String [Required] 10 digit customer phone number.

#####allowMarketing true or false or 1 or 0 [Required] status parameter.

Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=customer_status&keyword=mykeyword&phn=8885550001

**Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "details": "Contact Status was updated succesfully"
}

**Error messages:**
Case the customer status not receive marketing campains 

{
    "status":"error",
    "code":"400",
    "details": "This customer has decided to not receive Marketing campaigns by texting STOP"
}