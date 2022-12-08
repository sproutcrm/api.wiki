## Details.
The end point wallet returns contact data and loyalty points earned from POS via sending a phone number.

**Request Parameters**

| Key | Value           | Description                    | Required |
|-----|-----------------|--------------------------------|----------|
| act | wallet          | The action you are performing. | `true`     |
| phn | 31XXXXXX14 | The action you are performing. | `true`     |



**Request example:**

```
https://cid:sec@gateway.textripple.com/api-v3/?act=wallet&phn=31XXXXXX14
```

**Response** 

The response is returned as JSON string.
Schema:
```
{
   status: string,
   code: integer,
   description: string,
   details: string,
   customer_info:{
      phn: string,
      firstname: string,
      lastname: string,
      email: string,
      gender: string,
      address: string,
      city: string,
      county: string,
      state: string,
      zipcode: string,
      country: string,
      lat: decimal,
      lng: decimal,
      dob: string,
      anniversary: string,
      cdte: string,
      stmp: string
   },
   wallet: Object<Wallet> {
      business_name: string,
      business_id: string,
      points_source: string,
      points_location: string,
      points_balance: decimal,
      points_type: string,
      Rewards: Array<Rewards> [
         {
            reward_type: string,
            reward_points: decimal,
            reward_total: decimal,
            Reward_description: string
         }
      ]
   }
}
```

Example:
```json
{
   "status":"success",
   "code":"200",
   "description":"Ok",
   "details":"Wallet information of the contact 3189739014",
   "customer_info":{
      "phn":"31XXXXXX14",
      "firstname":"Sprout",
      "lastname":"Contact",
      "email":"contact@sprout.online",
      "gender":"m",
      "address":null,
      "city":null,
      "county":null,
      "state":"AL",
      "zipcode":null,
      "country":"USA",
      "lat":null,
      "lng":null,
      "dob":"1988-08-06",
      "anniversary":null,
      "cdte":"2020-05-28 13:05:48",
      "stmp":"2020-06-06 03:16:47"
   },
   "wallet":{
      "business_name":"Sprout test",
      "business_id":"miaaaa0001",
      "points_source":"treez",
      "points_location":"miaaaa0001_yte4otzizgfmntuxnzk1owewz",
      "points_balance":"2000.0000",
      "points_type":"Points",
      "Rewards":[
         {
            "reward_type":"%",
            "reward_points":"10",
            "reward_total":"10",
            "Reward_description":"10% OFF"
         },
         {
            "reward_type":"%",
            "reward_points":"30",
            "reward_total":"30",
            "Reward_description":"30% OFF"
         },
         {
            "reward_type":"%",
            "reward_points":"40",
            "reward_total":"40",
            "Reward_description":"40% OFF"
         }
      ]
   }
}
```

**Error messages:**

Case the customer doesn’t exist in Sprout  
```json
{
   "status":"error",
   "code":"401",
   "description":"Unauthorized",
   "details":"Phone number does not exist in our database"
}
```



