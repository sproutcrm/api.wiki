#send()

####Details The send action delivers a text message to a recipient's handset.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

#####phn String [Required] 10 digit customer phone number.

#####txt String [Optional] Max length 120 character string.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=send&key=mykeyword&phn=8885550001&txt=Hello+out+there
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "details":"Message accepted.",
    "ticket":"XXXXX-XXXXX-XXXXX-XXXXX"
}