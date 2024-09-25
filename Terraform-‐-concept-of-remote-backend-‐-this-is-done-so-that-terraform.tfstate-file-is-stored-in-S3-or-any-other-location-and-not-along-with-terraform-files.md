1)	Create an ec2 instance: main.tf
![image](https://github.com/user-attachments/assets/87947cda-fede-4b77-b1a3-db40b748c53e)
2)	Go to the file where terraform main is stored. Use cmds –terraform init, terraform plan and terraform apply

3)	Use terraform show to see the statefile
![image](https://github.com/user-attachments/assets/f5b082e6-5a23-480a-9bb8-89b160abc818)

 


4)	Create S3 bucket- in main.tf . run the script – terraform apply
 
![image](https://github.com/user-attachments/assets/5e4cf4b5-a07d-4e42-aa9e-c0a03227981d)

5)	Delete the terraform.tfstate file
6)	Use the concept of S3 as remote backend – search for documentation for remote backend S3
7)	Write the backend.tf file using the documentation

 
![image](https://github.com/user-attachments/assets/c80d9179-6964-4653-8466-b10f8709cdd0)
![image](https://github.com/user-attachments/assets/ec78170d-065a-4144-b231-9be3190a62a3)


 

8)	Run the script along with backend.tf – use terraform init and terraform apply
9)	Once done, check the S3 bucket. It will have the terraform.tfstate file
