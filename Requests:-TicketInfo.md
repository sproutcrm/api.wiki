Details The ticketinfo action allows you to retrieve information about a text message you have successfully queued. The send action returns a ticket id when a text message is accepted. This ticket id can then be used as a receipt to lookup the status of the message after it has been processed by the wireless providers.

####Request Parameters

#####act String [Required] The action you are performing.

#####tck String [Required] Ticket received from the send or optin action.

####Example Request We don't recommend using GET requests, but this is what it would look like.

https://cid:sec@gateway.textripple.com/api-v3/?act=ticketinfo&tck=XXXXX-XXXXX-XXXXX-XXXXX
####Response The response is returned as JSON string.

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    "dte":"2015-12-28",
    "cdte":"2015-12-28 21:02:31",
    "cid":"mixxxx0001",
    "keyword":"mykeyword",
    "phn":"8885550001",
    "txt":"Hello out there",
    "om_id":"XXXXX-XXXXX-XXXXX-XXXXX",
    "om_code":"2",
    "om_desc":"",
    "ip":"192.168.1.1",
    "res_code":"200",
    "res_msg":"Message accepted.",
    "linked_id":"0",
    "stmp":"2015-12-28 21:02:31"
}