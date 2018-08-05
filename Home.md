Welcome to the core wiki!

## APIS

### get_metrics:
method--> GET </br>
endpoint--> http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com/get_metric </br>
Params--> userid, start_timestamp, end_timestamp, metric_label </br>

Examples

    1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=steps </br>

    2. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=hydration </br>

    3. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=distance </br>


### get_max_metrics:
method--> GET </br>
endpoint--> http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com/get_max_metric </br>
Params--> userid, start_timestamp, end_timestamp, metric_label </br>

Examples

    1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com/get_max_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=heart_rate </br>

