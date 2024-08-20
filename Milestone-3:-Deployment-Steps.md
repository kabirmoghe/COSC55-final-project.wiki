# Overview
At this point, the focus of our project has remained on developing an AWS-based solution that allows for secure access, retrieval, and modification of data within a cloud-computing environment, implemented specifically with the particular help of AWS Lambda and KMS key encryption. 

For the purpose of deploying this environment, we began by breaking down our intended pipeline step by step, working backwards from the internal components of the environment a user would seek to access (e.g. the data).

## VPC
Here, we deployed a VPC environment to ultimately house the: 
* Data (i.e. RDS and potentially DynamoDB in the future)
* Lambda function that would grab use decryption to access and grab the data

This involved setting up the subnets (public & private) to allow for certain access between the contents of the VPC and external components like EC2.
<img width="1430" alt="VPC" src="https://github.com/user-attachments/assets/f95b1b28-9df1-46dd-baea-77494e8766d8">


## RDS
<img width="1188" alt="RDS DB" src="https://github.com/user-attachments/assets/4bf2a3e8-9aef-4b0e-9991-64ee23a81185">

## Secrets Manager
<img width="1392" alt="Secrets Manger" src="https://github.com/user-attachments/assets/8ac6eb20-d773-4352-af91-9cb6bd250529">

## Lambda
<img width="1512" alt="Lambda" src="https://github.com/user-attachments/assets/428b03f2-562c-406b-b579-3fbb9e05d06e">
<img width="1405" alt="Lambda Snippet" src="https://github.com/user-attachments/assets/3dea7f9f-3d2e-49a0-8893-160ae976decf">

## CloudWatch
<img width="1174" alt="CloudWatch" src="https://github.com/user-attachments/assets/5cba472c-473f-4a43-babf-1c399fc6d7a9">

## EC2
<img width="1263" alt="EC2" src="https://github.com/user-attachments/assets/bf3ff7eb-142f-4a76-97dc-e2eb7dae3df4">

# Next Steps/Issues