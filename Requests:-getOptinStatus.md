The getOptinStatus action allows you to request the status of a phone number.

It returns responses for 4 scenarios: 

* details: "Optin does not exist in the database"

* details: "7813308480 is pending reply for the abc text club."

* details: "5132533207 is already a member of the KEYWORD text club."

* details: "5132533207 has opted out of KEYWORD and can only rejoin using their handset."


####Request Parameters

#####act String [Required] The action you are performing.

#####phn String [Required] 10 digit customer phone number.

#####key String [Required] keyword

#####CID String [Required] Sprout's CID


***

####Response The responses are returned as JSON string.

`{`
`status: "success",`
`code: "200",`
`description: "Ok",`
`details: "Optin does not exist in the database"`
`}`

`{`
`status: "error",`
`code: "401",`
`description: "Unauthorized",`
`details: "7813308480 is pending reply for the abc text club."`
`}`

`{`
`status: "error",`
`code: "400",`
`description: "Bad Request",`
`details: "5132533207 is already a member of the KEYWORD text club."`
`}`

`{`
`status: "error",`
`code: "401",`
`description: "Unauthorized",`
`details: "5132533207 has opted out of KEYWORD and can only rejoin using their handset."`
`}`

