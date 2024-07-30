1) search for AWS CLI official documentation and install aws cli using the command in the cmd prompt. check using aws --version and python --version
![image](https://github.com/user-attachments/assets/88d25cda-7691-4de7-82bd-de581464e614)

2)Use command aws configure and connect aws account by providing access key id, secret access key, region name and output format as json
3)aws s3 ls - this command gives the list of aws s3 buckets
4)Search for aws cli reference ec2  - run instances - and specify the values for the required parameters for creating a ec2 instance in the cli

aws ec2 run-instances --image-id <ami-> --instance-type t2.micro --key-name <> --subnet-id <> --security-group-ids <> --tag-specifications=ResourceType=instance,Tags=[{Key=Name,Value=MyInstance}]