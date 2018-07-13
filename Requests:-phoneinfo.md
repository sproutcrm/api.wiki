phoneinfo()

####Details This action allows you to retrieve demographic information from a single active text club member.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

#####phn String [Required] 10 digit customer phone number.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=phoneinfo&key=mykeyword&phn=8885550001
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "phn":"8885550001",
    "firstname":"John",
    "lastname":"Doe",
    "email":"johndoe@example.com",
    "gender":"m",
    "address":null,
    "city":null,
    "county":null,
    "state":"CA",
    "zipcode":"90210",
    "country":"USA",
    "lat":null,
    "lng":null,
    "dob":"1975-05-10",
    "anniversary":null,
    "carrier":"383"
}