Details The optin action initiates the permission required for your software to be able to send text messages to a phone number. The optin action sends a one-time text message to a recipient's handset asking them to respond with the word YES to allow your software to send recurring text messages to them. No actions (send, phoneinfo, etc) may be performed on a phone number that has not responded YES to confirm.

Because the optin action itself sends a text message to a recipient's handset, we only allow this action to be performed once. Additional requests would be considered recurring and are thus denied.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

#####phn String [Required] 10 digit customer phone number.

#####status String [Optional] Optional parameter, expects FALSE or TRUE

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=optin&key=mykeyword&phn=8885550001
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "details":"8885550001 was added to the keyword [mykeyword] and is waiting confirmation.",
    "ticket":"2115F-1228H-13006-XXXXX"
}

----

Note about the parameter **Status**: 
If the value of the parameter is FALSE the customer will be subscribed as blocked. (Padlock)
If the value of the parameter is TRUE the customer will be subscribed as active.