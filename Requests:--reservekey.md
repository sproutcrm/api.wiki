Details The reservekey action adds an available keyword to your account. Please be advised that additional keywords may increase your monthly bill.

*This action is not available by default. Please contact service@textripple.com to inquire.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Max length 20 character string.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=reservekey&key=newkeyword
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "details":"[newkeyword] has been reserved."
}