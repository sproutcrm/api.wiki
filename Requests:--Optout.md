Details The optout action cancels the enrollment of a phone number within your text club. This action is irreversible and a phone number may only rejoin/opt back in using their mobile phone.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

#####phn String [Required] 10 digit customer phone number.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=optout&key=mykeyword&phn=8885550001
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "details":"8885550001 has been removed from the [mykeyword] text club."
}