# UserServlet:
## **Login : /login**

## POST

## request
{
	"userName":"John",
	"password":"3229c1097c00d497a0fd282d586be050"
}

## response {status: String , user_info : JSONObject , machine_list : JSONArray}


{
    "user_info": {
        "balance": 100,
        "name": "John",
        "phone_number": 1112223344,
        "bonus_point": 20,
        "email": "hello@yahoo.com"
    },
    "machine_list": [
        {
            "MachineID": 233,
            "pricePerService": 2.0999999046325684,
            "locatedAt": "1234 Center Dr",
            "startsAt": "2019-02-20 14:15:23.0",
            "WaitedBy": 0,
            "UsedBy": 1111,
            "status": 3,
            "waitingCapacity": 1
        }
    ],
    "status": "OK"
}

## GET

## request : session
## response {status: String , user_info : JSONObject , machine_list : JSONArray}

{
    "user_info": {
        "balance": 100,
        "name": "John",
        "phone_number": 1112223344,
        "bonus_point": 20,
        "email": "hello@yahoo.com"
    },
    "machine_list": [
        {
            "MachineID": 233,
            "pricePerService": 2.0999999046325684,
            "locatedAt": "1234 Center Dr",
            "startsAt": "2019-02-20 14:15:23.0",
            "WaitedBy": 0,
            "UsedBy": 1111,
            "status": 3,
            "waitingCapacity": 1
        }
    ],
    "status": "OK"
}

