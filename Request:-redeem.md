Use the act redeem in your request to communicate to Sprout of the redemption of a reward with loyalty points from the method "wallet" and send the details of the transaction.

## Details.
Use the act redeem in your request to communicate to Sprout of the redemption of a reward and send the details of the transaction.

**Request Parameters**

#####act String [Required] The action you are performing.

#####phn String [Required] 10 digit customer phone number.

#####id_reward String [Required] id of reward

#####transaction_id String [Required] id of POS transaction.

#####transaction_details [TEXT] expect an array with all transaction details.



**Example of a request:**

End Point: End point: https://cid:sec@gateway.textripple.com/api-v3/?act=redeem&phn=8885550001&id_reward=1&transaction_id=12234&transaction_details

####Response The response is returned as JSON string.

`status: "success",
code: "200",
description: "Ok",
details: "Points redemption registered"
`

**Error messages:**

Error, reward doesn’t exist in the database.
`status: "error",
code: "401",
description: "Unauthorized",
details: "Reward doesn't exist in the database"
`
Error, the transaction had been already stored in Sprout.
`status: "error",
code: "401",
description: "Unauthorized",
details: "Redeem already stored in Sprout"
`