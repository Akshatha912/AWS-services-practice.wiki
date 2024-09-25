1)	Write a terraform main.tf file . Here create a ec2 instance
2)	If we need different infrastructure requirements for different teams, we use workspaces. Here we have 3 teams – dev, stage, prod
3)	Use cmd –terraform workspace new dev and create a new team. Repeat the same for stage and prod
 
 
![image](https://github.com/user-attachments/assets/eff5a5cc-40a8-4c5c-94d8-b0e93bf506b0)
![image](https://github.com/user-attachments/assets/5504d871-e721-4fd7-942d-0eb59049460c)










4)	To go inside dev, use terraform workspace select dev
5)	Initialize – terraform init
 
![image](https://github.com/user-attachments/assets/6b37dee5-c695-4a49-922a-69e4fc2f332f)
![image](https://github.com/user-attachments/assets/3d646657-f1c8-4411-a286-a2339d7bff94)

 









6)	Terraform apply
 
![image](https://github.com/user-attachments/assets/2430ad6c-03a5-4297-8dc1-4ec4a03e31fa)


7)	Terraform.tfstate file is created for dev
8)	We can create terraform.tfvars for each team and make change according to the requirements 
eg: dev_terraform.tfvars can have instance_type = “t2.micro”
    stage_terraform.tfvars can have instance_type = “t3.medium”
    prod_terraform.tfvars can have instance_type = “t3.xlarge”

![image](https://github.com/user-attachments/assets/246931e0-133d-46ef-95cc-bfcf0d241cdb)

