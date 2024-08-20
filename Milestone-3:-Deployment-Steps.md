# Overview
At this point, the focus of our project has remained on developing an AWS-based solution that allows for secure access, retrieval, and modification of data within a cloud-computing environment, implemented specifically with the particular help of AWS Lambda and KMS key encryption. 

For the purpose of deploying this environment, we began by breaking down our intended pipeline step by step, working backwards from the internal components of the environment a user would seek to access (e.g. the data).

## VPC
Here, we deployed a VPC environment to ultimately house the
1. data (i.e. RDS and potentially DynamoDB in the future)
2. Lambda function that would grab use decryption to access and grab the data

This involved setting up the subnets (public & private) to allow for certain access between the contents of the VPC and external components like EC2.
<img width="1430" alt="VPC" src="https://github.com/user-attachments/assets/f95b1b28-9df1-46dd-baea-77494e8766d8">

## RDS
* Our next step was to actually set up a place for the data to be housed.
* Since it works well with Secrets Manager and automated encryption via KMS, we chose to use an RDS database.
* The DB now lies within the existing VPC so that it can be accessed by Lambda.
* Note that this serves as an example data sources and will likely be supplemented in the future by S3 buckets, DynamoDB tables, etc.
<img width="1188" alt="RDS DB" src="https://github.com/user-attachments/assets/4bf2a3e8-9aef-4b0e-9991-64ee23a81185">

## Secrets Manager
* We then went about actually credentials symmetrically encrypted via KMS, managed by Secrets Manager
* In addition to pairing this key up with RDS, we enabled relatively frequent rotation (weekly for now, though this is likely to change depending on how useful it would be to do so).
* In essence, these credentials would be required to tap into the above RDS data and read/write.
<img width="1392" alt="Secrets Manger" src="https://github.com/user-attachments/assets/8ac6eb20-d773-4352-af91-9cb6bd250529">

## Lambda
* In order for a user to be able to actually access and perform certain queries on the RDS data, they would need something to decrypt the credentials, execute their desired actions, and return a response.
* We went about this by using Lambda, the main executing portion of this environment. 
* We set up a Lambda function that is connected to the RDS database instance and lies within the same VPC, with security groups configured so as to allow outbound access to the data (though this may be unnecessary and will be addressed in the future).
<img width="1512" alt="Lambda" src="https://github.com/user-attachments/assets/428b03f2-562c-406b-b579-3fbb9e05d06e">
***
The code for the Lambda function works to do the following:
1. Retrieve the decrypted current version of the credentials from Secrets Manager
2. Apply the user's query in PostgreSQl on the RDS data cluster
3. Return a response to the user's EC2 instance.

[See snippet below]

<img width="1405" alt="Lambda Snippet" src="https://github.com/user-attachments/assets/3dea7f9f-3d2e-49a0-8893-160ae976decf">

## CloudWatch
* With CloudWatch, we have simply used it so far for logging and monitoring the output from Lambda
* This helps to ensure that there is proper use from the user side, that retrieval of credentials functions properly, and that the queries are being applied.
<img width="1174" alt="CloudWatch" src="https://github.com/user-attachments/assets/5cba472c-473f-4a43-babf-1c399fc6d7a9">

## EC2
* Here, we set up EC2 as the user's entryway into this environment. They send queries, which are taken by Lambda, and returned a response.
<img width="1263" alt="EC2" src="https://github.com/user-attachments/assets/bf3ff7eb-142f-4a76-97dc-e2eb7dae3df4">

# Next Steps/Issues
Much work is left to be done with expanding on the types of secure data lie within cloud-computing environment. Additionally, Lorenzo and I will look in more depth at what needs to be done on the EC2 front to emulate a real test scenario as well as implementing penetration tests.