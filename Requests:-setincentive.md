Details The setincentive action defines the initial text message your customers will receive when opting in to your text club. The opt-in incentive text message should contain an offer to attract enrollment.

*This action is not available by default. Please contact service@textripple.com to inquire.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

#####txt String [Required] Max length 120 character string.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=setincentive&key=mykeyword&txt=Show+this+text+and+receive+50%+OFF!
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "details":"Incentive message has been set."
}