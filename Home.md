Welcome to the core wiki!

## APIS

## endpoint
http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000

## /get_metrics
#### method
GET
#### Params
userid, start_timestamp, end_timestamp, metric_label

#### Examples GET

    1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=steps

    2. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=hydration

    3. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=distance



Note: When calling in a compose infrastructure use `achcore` instead of `ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000`

## /get_max_metrics:
#### method
GET
#### Params
userid, start_timestamp, end_timestamp, metric_label

#### Examples

    1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_max_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=heart_rate


## /is_uid_available
#### Params
userid
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/is_uid_available?userid=0000000000

## /get_questions
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_questions

## /get_sports
#### Examples GET
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_sports

## /register_user_info
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/register_user_info<br/>
body : {
	"userid": "0000000000",
	"name": "test0",
	"email": "test0@test.com",
	"role": "athlete",
	"org": "SJSU",
	"age": 21,
	"gender": "M",
	"height": "190",
	"weight": "190",
	"s_id": "1"
}

## /save_response
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/save_response<br/>
body : {
	"user_id":"0123456789",
	"answers": [{
		"qid": "1",
		"ans": true
	},{
		"qid": "2",
		"ans": false
	},{
		"qid": "3",
		"ans": true
	},{
		"qid": "4",
		"ans": false
	},{
		"qid": "5",
		"ans": false
	}]
}

## /edit_qstn_response
#### Examples POST
1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/edit_qstn_response<br/>
body : {
	"user_id":"0123456789",
	"answers": [{
		"qid": "1",
		"ans": true
	},{
		"qid": "2",
		"ans": false
	},{
		"qid": "3",
		"ans": true
	},{
		"qid": "4",
		"ans": false
	},{
		"qid": "5",
		"ans": false
	}]
}

