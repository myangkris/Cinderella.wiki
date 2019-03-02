# UserServlet:
## **Login : /login**

## POST

## request
{
	"name":"mtoasf",
	"password":"3229c1097c00d497a0fd282d586be050"
}

## response {status: String , userInfo : JSONObject , machineList : JSONArray}


{
    "Authorization": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2Vycy9Uek1Vb2NNRjRwIiwibmFtZSI6Im10b2FzZiIsInNjb3BlIjoidGhpcyBpcyBteSBjdXN0b20gU2VjcmV0IGtleSBmb3IgYXV0aG5ldGljYXRpb24ifQ.YEM2VELpT7PyuopCvXai-nOnjuA1yADIHSwyG4Mxlew",
    "userInfo": {
        "bonusPoints": 0,
        "phoneNumber": 1111,
        "balance": 100,
        "name": "mtoasf",
        "email": "aaaa@gmail.com"
    },
    "machine_list": [
        {
            "MachineID": 233,
            "pricePerService": "2.1",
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

## request 
Header
{
	"Authorization": [token]
}

## response {status: String , user_info : JSONObject , machine_list : JSONArray}

{
    "Authorization": "eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2Vycy9Uek1Vb2NNRjRwIiwibmFtZSI6Im10b2FzZiIsInNjb3BlIjoidGhpcyBpcyBteSBjdXN0b20gU2VjcmV0IGtleSBmb3IgYXV0aG5ldGljYXRpb24ifQ.YEM2VELpT7PyuopCvXai-nOnjuA1yADIHSwyG4Mxlew",
    "userInfo": {
        "bonusPoints": 0,
        "phoneNumber": 1111,
        "balance": 100,
        "name": "mtoasf",
        "email": "aaaa@gmail.com"
    },
    "machine_list": [
        {
            "MachineID": 233,
            "pricePerService": "2.1",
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

## **Register : /register**

## POST

## request

{
	"name":"mtoasf",
	"password":"3229c1097c00d497a0fd282d586be050",
	"email": "aaaa@gmail.com",
	"phoneNumber": "1111"
	
}

## response

{
    "status": "OK"
}


## **Pay : /pay**

## GET

## request

{
	"name" : "mtoasf"
}

## response

{
    "balance": "88.0",
    "status": "OK"
}

