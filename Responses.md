Responses

All responses are in the form of a JSON string. Within each returned JSON, three parameters will always exist: status, code, and description.

status will either be success or error.

code will match the basic HTTP response codes.

description will match the basic HTTP response codes description.

Below is a list of the possible codes and their descriptions.

200 = Ok

400 = Bad Request

401 = Unauthorized

403 = Forbidden

404 = Not Found

405 = Method Not Allowed

500 = Internal Server Error

####Examples A response from a successful request

{
    "status":"success",
    "code":"200",
    "description":"Ok",
    ...
}
A response from a bad or unauthorized request

{
    "status":"error",
    "code":"401",
    "description":"Unauthorized",
    ...
}