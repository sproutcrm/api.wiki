Details The keywordavailability action checks if a keyword is available.

*This action is not available by default. Please contact service@textripple.com to inquire.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Max length 20 character string.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=keywordavailability&key=newkeyword
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "available":"yes",
    "details":"[newkeyword] is available."
}