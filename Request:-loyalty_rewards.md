# Loyalty Rewards

The Loyalty Rewards (loyalty_rewards) endpoint can Create, Update and Delete Rewards using API-v3 via POST.

## Endpoint

```text
https://cid:sec@gateway.textripple.com/api-v3/?act=loyalty_rewards&opt=add
```

The endpoint use two required fields:

**act:** It is `loyalty_rewards` to all requests.

**opt:** Can be `add`, `update` or `delete`.

## Add Reward

To create a new Reward the following form-data are required:

**loid:** An location id.

**type:** A string value, can be `dollar` or `percent`. Any other value will be `dollar` by default.

**points:** A numeric value.

**total** A numeric value.

**title:** A string value.

**description:** A string value.

**Endpoint**

```text
https://cid:sec@gateway.textripple.com/api-v3/?act=loyalty_rewards&opt=add
```

**Response**

```json
{
  "status": "success",
  "code": "200",
  "description": "Ok",
  "data": {
    "id": "5"
  }
}
```

**Note:** The `id` returned is used to Update and Delete Rewards.

## Update Reward

To update a Reward the following form-data is required:

**id:** An ID of Reward.

The next form-data fields are optional to update Reward (at least one of them should be sent):

**loid:** An location id.

**type:** A string value, can be `dollar` or `percent`. Any other value will be `dollar` by default.

**points:** A numeric value.

**total** A numeric value.

**title:** A string value.

**description:** A string value.

**Endpoint**

```text
https://cid:sec@gateway.textripple.com/api-v3/?act=loyalty_rewards&opt=update
```

**Response**

```json
{
  "status": "success",
  "code": "200",
  "description": "Ok",
  "data": {
    "updated": true
  }
}
```

## Delete Reward

To delete a Reward the following form-data is required:

**id:** An ID of Reward.

**Endpoint**

```text
https://cid:sec@gateway.textripple.com/api-v3/?act=loyalty_rewards&opt=delete
```

**Response**

```json
{
  "status": "success",
  "code": "200",
  "description": "Ok",
  "data": {
    "deleted": true
  }
}
```

## Response error

A response show an error only in 3 cases likes these:

If a request is sent as **not** POST:

```json
{
  "status": "error",
  "code": "405",
  "description": "Method Not Allowed"
}
```

If required field is empty or not exists:

```json
{
  "status": "error",
  "code": "400",
  "description": "Bad Request",
  "message": "Missing arguments, please check again.",
  "arguments": {
    "act": "loyalty_rewards",
    "opt": "update",
    "type": "percent",
    "points": "12",
    "requestType": "POST",
    "cid": "miaaaa0001"
  }
}
```

If a database error has found, for example an error as a bad location id:

```json
{
  "status": "error",
  "code": "400",
  "description": "Bad Request",
  "message": "SQLSTATE[23000]: Integrity constraint violation: 1452 Cannot add or update a child row: a foreign key constraint fails (`admin_tr_db`.`r_gbits_rewards_tbl`, CONSTRAINT `r_gbits_rewards_tbl_ibfk_2` FOREIGN KEY (`loid`) REFERENCES `r_gbits_location_tbl` (`location_id`))"
}
```
