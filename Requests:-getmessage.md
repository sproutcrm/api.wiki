Details The getmessage action retrieves the standard return text message your customers receive when texting to your keyword.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=getmessage&key=mykeyword
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "txt":"Thank you for contacting ACME services. Call us at 8885551212 or email us at info@acmeservices.com."
}