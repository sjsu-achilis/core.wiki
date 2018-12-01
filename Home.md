Welcome to the core wiki!

## APIS

## endpoint
http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000

## /is_uid_available
Use this api to check if a userid can be used to register
#### Params
userid
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/is_uid_available?userid=0000000000

## /login_info
use this api to signup a user
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/login_info<br/>
```
post data : {
	"userid": "0000000000",
	"name": "test0",
	"email": "test0@test.com",
	"password": "test1234"
}
```
## /get_sports
use this api to get the available sports to choose from
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_sports

## /register_user_info
use this to register user info data after signup
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/register_user_info<br/>
```
post data : {
	"userid": "0000000000",
	"role": true,
	"org": "SJSU",
	"age": 21,
	"gender": "M",
	"height": "190",
	"weight": "190",
	"s_id": "1"
}
```
role: true for athlete and false for coach

## /update_user_info
use this to update user info data
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/update_user_info<br/>
```
post data : {   
    "userid": "dev1234",
    "name": "Freddie Flintoff",
    "email": "flintoff@gmail.com",
    "weight": 200,
    "gender": "M",
    "age": 30,
    "height": 190,
    "role": false,
    "organization": "SJSU",
    "sport_id": "1"
}
```
## /get_user_info
use this to login and get user info data
#### Examples POST : Use this for login
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_user_info
```
post data : {
	"userid": "0000000000",
	"password": "test1234"
}
```
<b>NOTE:</b> response will be "user not registered" or "password invalid" or userinfo if sucess

#### Params
userid
#### Examples GET: use this to get data after login
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_user_info?userid=0000000000


## /get_questions
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_questions

## /save_response
use this to save response to questionaire
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/save_response<br/>
```
body : {
	"user_id":"0123456789",
	"answers": [{
		"qid": "1",
		"ans": "true"
	},{
		"qid": "2",
		"ans": "false"
	},{
		"qid": "3",
		"ans": "true"
	},{
		"qid": "4",
		"ans": "false"
	},{
		"qid": "5",
		"ans": "false"
	}]
}
```

## /edit_qstn_response
use this to edit questionire data
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/edit_qstn_response<br/>
```
body : {
	"user_id":"0123456789",
	"answers": [{
		"qid": "1",
		"ans": "true"
	},{
		"qid": "2",
		"ans": "false"
	},{
		"qid": "3",
		"ans": "true"
	},{
		"qid": "4",
		"ans": "false"
	},{
		"qid": "5",
		"ans": "false"
	}]
}
```
## /register_device_key
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/register_device_key<br/>
```
body : {
	"user_id": "0000000000",
	"device_key": "1234"
}

```
## /get_device_key
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_device_key?userid=0000000000


## /register_injury
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/register_injury<br/>
```
body : {
        "userid": "0000000000",
        "date": "2018-11-15 23:06:00",
        "region": "ankle",
        "type": "overuse",
        "location": "left",
        "desc": "Left ankle sprain occurred during training. The athlete was performing ball drills and the injury occurred during lateral movement. Training session was for speed and lasted 2 mins prior to the injury.",
        "intensity": 8

}

```
NOTE: for current date keep the date field as null.

## /get_injury_history
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_injury_history?userid=2134225533

## /get_id_from_device_key
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_id_from_device_key?device_key=123

## /get_question_response
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_question_response?userid=2134225533

## /post_event
use this to register a calander event
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/post_event<br/>
```
body : {
	"userid": "dev1234",
	"title": "test1",
	"desc": "this is a test",
	"start": {
		"year": "2018",
		"month": "11",
		"day": "20",
		"hours": "12",
		"minutes":"00",
		"seconds": "00"
	},
	"end":{
		"year": "2018",
		"month": "11",
		"day": "20",
		"hours": "12",
		"minutes":"30",
		"seconds": "00"
	}
}
```

## /get_event
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_event?userid=dev1234

## /register_app_instance
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/register_app_instance<br/>
```
body: {
       "userid": "1234",
       "appid": "223234242424242",
}
```

## /get_coach_types
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_coach_types


## /get_athelete_ids
#### Params
coachid   <<--this is same as userid
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_athelete_ids?coachid=dev1234

## /register_coach_student
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/register_coach_student<br/>
```
body: {
	"userid": "dev1234",
	"type_id": 1,
	"athlete_ids": ["2134225533","1342252213","1673662323","9978656676","1414252511"]
}
```
## /get_athletes_for_coach
#### Params
coachid   <<--this is same as userid
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_athletes_for_coach?coachid=dev1234

## /get_daily_health_data
#### Params
userid, start_date, end_date    << -- > The date format is MM-DD-YYYY
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_daily_health_data?userid=2134225533&start_date=10-29-2015&end_date=11-15-2015

## /add_day_data
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/add_day_data<br/>
```
body: {
	"date":"11-27-2018",
	"userid": "dev1234",
	"type": "steps",
	"value": "2045",
	"add_type": "once"
}
```
<b>IMPORTANT</b>: the data format should be following:

<b>date</b>: mm-dd-yyyy<br/>
<b>type</b>: should be any of these 9 types --> calories (in cal), steps, floors, distance (in meters), minutes_sitting, minutes_of_slow_activity, minutes_of_moderate_activity, minutes_of_intense_activity, calories_activty (in cal)<br/>
<b>add_type</b>: "once" for once in a day update. "increment" for many times in a day update like calories<br/>

## /get_session_questions
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_session_questions

## /register_session_info
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/register_session_info<br/>
```
body: {
	"userid":"2134225533",
	"date":"",
	"start":"09:00:00",
	"end":"09:45:30",
	"answers": [{
		"q_id":"0",
		"val":"6"
	},{
		"q_id":"1",
		"val":"6"
	},{
		"q_id":"2",
		"val":"6"
	},{
		"q_id":"3",
		"val":"6"
	},{
		"q_id":"4",
		"val":"6"
	},{
		"q_id":"5",
		"val":"6"
	},{
		"q_id":"6",
		"val":"6"
	}]
}
```
<b>IMP:</b> date can be blank or "mm-dd-yyyy". Start and end is in format H:M:S. val should always be an integer from 1-10

## /get_session_info
#### Params
userid, start_date, end_date    << -- > The date format is MM-DD-YYYY
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_session_info?userid=2134225533&start_date=06-07-2015&end_date=07-07-2015

## /get_session_id
#### Params
userid, date   << -- > The date format is MM-DD-YYYY
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_session_id?userid=2134225533&date=07-07-2015

## /update_session_info
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/update_session_info<br/>
```
body: {
	"userid":"2134225533",
	"session_id":61,
	"date":"07-07-2015",
	"start":"10:00:00",
	"end":"11:45:30",
	"answers": [{
		"q_id":"0",
		"val":"5"
	},{
		"q_id":"1",
		"val":"7"
	},{
		"q_id":"2",
		"val":"6"
	},{
		"q_id":"3",
		"val":"8"
	},{
		"q_id":"4",
		"val":"6"
	},{
		"q_id":"5",
		"val":"6"
	},{
		"q_id":"6",
		"val":"10"
	}]
}
```
<b>IMP:</b> date can be blank or "mm-dd-yyyy". Start and end is in format H:M:S. val should always be an integer from 1-10

## /get_forecast
#### Params
userid, start_date   << -- > The date format is MM-DD-YYYY
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_forecast?userid=2134225533&start_date=05-08-2016
