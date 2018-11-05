Welcome to the core wiki!

## APIS

## get_metrics:
#### method
GET
#### endpoint
http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_metric
#### Params
userid, start_timestamp, end_timestamp, metric_label

#### Examples

    1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=steps

    2. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=hydration

    3. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=distance
    
    4. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_questions



Note: When calling in a compose infrastructure use `achcore` instead of `ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000`

## get_max_metrics:
#### method
GET
#### endpoint
http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_max_metric
#### Params
userid, start_timestamp, end_timestamp, metric_label

#### Examples

    1. http://ec2-54-201-123-10.us-west-2.compute.amazonaws.com:5000/get_max_metric?userid=2134225533&start_timestamp=2018-08-01&end_timestamp=2018-08-05&metric_label=heart_rate

