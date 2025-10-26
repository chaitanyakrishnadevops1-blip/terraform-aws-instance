# AWS EC2 INSTANCE 

This module creates EC2 instance

### inputs 

* ami_id - (optional)   ****ami-000de4bbd1c7caaf7***
* instance_type -(Required) user must apply t3.micro or t3.small or t3.medium
* sg_ids - (Required) user must apply list of security ids  attach to ec2-instance
* tags - (optional)  user must apply list of tags attach to ec2 instance

### outputs 
*public_ip - Public IP of the instance created 
*private_id - Private IP of the instance created

instanceid: instanceid created 