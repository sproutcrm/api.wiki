Details The getincentive action retrieves the initial text message your customers will receive when opting in to your text club.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=getincentive&key=mykeyword
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "txt":"Thank you for joining our text club. Show this text on your next visit to receive 50% OFF!"
}