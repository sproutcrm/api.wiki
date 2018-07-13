clubinfo()

####Details The clubinfo action returns summary information about your keyword (text club). The statuses are interpreted as follows:

unconfirmed = Number of members who received the optin message but have not responded YES.

confirmed = Number of members who have given permission to receive recurring messages. Additional operations can be performed on these numbers.

blocked = Number of members whose phone numbers are blocked by their wireless provider from receiving text messages from short codes.

optedout = Number of members who have chosen to deny further receiving any recurring messages. These members may rejoin the text club, but only by opting in through their handset.

####Request Parameters

#####act String [Required] The action you are performing.

#####key String [Required] Your account keyword.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=clubinfo&key=mykeyword
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "unconfirmed":"25",
    "confirmed":"690",
    "blocked":"14",
    "optedout":"62"
}