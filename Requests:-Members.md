Details This action allows you to retrieve a full list of active text club members. The date parameters allow you to specify a timeframe that corresponds to your customers' opt-in date.

*This action is not available by default. Please contact service@textripple.com to inquire.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

#####beg Date [Optional] Beginning date of range. Accepted format is YYYY-MM-DD. If this parameter is not set, it will default to the earliest available record.

######end Date [Optional] Ending date. Accepted format is YYYY-MM-DD. Can only be used if beg is provided and is a valid date or empty string. If this parameter is not set, it will default to the current date.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=members&key=mykeyword&beg=2015-03-01
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "members":[{
        "phn":"8885550001",
        "opt_in_dte":"2015-10-15",
        "firstname":"John",
        "lastname":"Doe",
        "email":"johndoe@example.com",
        "gender":"m",
        "address":null,
        "city":null,
        "county":null,
        "state":"NC",
        "zipcode":"55555",
        "country":"USA",
        "dob":"1975-05-10",
        "anniversary":null
    },{
        "phn":"8885550002",
        "opt_in_dte":"2015-10-16",
        "firstname":"Jane",
        "lastname":"Doe",
        "email":"janedoe@example.com",
        "gender":"f",
        "address":null,
        "city":null,
        "county":null,
        "state":"NC",
        "zipcode":"55555",
        "country":"USA",
        "dob":"1980-02-21",
        "anniversary":null
    }]
}