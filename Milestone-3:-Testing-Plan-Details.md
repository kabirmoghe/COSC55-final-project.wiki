# Overview
As of now, we have tested the existing components/services within our environment for their functionality, ensuring they are up and running, and attempted at making sure they can communicate between themselves as need be.

## Deployment
We specifically ensured that each of the components below are running and could be deployed properly.
1. RDS & corresponding VPC
2. Lambda (deployment and necessary packages within environment for proper function execution)
3. Secrets Manager & KMS (ensuring creation of credentials for RDS DB)
3. EC2 (creation of instance for user)

After going through multiple iterations and ironing out issues with certain IAM-role related problems, the above components are running smoothly. (See deployment page for further information.)

## Security and "Communication"
In order for the environment to work properly, much work had to be done with regards to security groups and VPC subnets, as we wanted to limit access to only the necessary components while making sure they could actually access one another's information as desired. 
* For example, with EC2, though no outbound rules are required in order to access Lambda, since Lambda is triggered by events, we had to make sure that the user input could be processed properly. While this is almost entirely working, there are a few hitches in the pipeline that have been fixed for now via hardcoding (i.e. the DB query).
* Additionally, the Lambda function needs to be able to access multiple things: a) the Secrets Manager key via the Boto3 client, b) the RDS database in order to be able to query the data, and ultimately c) return a response to EC2. 

a) For this, we had to ensure internet access and it seemed to work properly.
b) With RDS, this wasn't much of a problem since we could connect the two via RDS given that they lay within the same VPC.
c) This step required adding outbound rules so that Lambda could access the EC2 security group.

## End-to-End Testing
For now, while we don't have end-to-end tests initiated from EC2, we do have tests beginning with Lambda with hardcoded tests that emulate requests that would be sent by a user using the EC2 instance. 
* Essentially, our current tests send certain queries (e.g. adding/retrieving data to the RDS database) to Lambda, which gets the credentials after KMS/Secrets Manager decrypts them, and then runs the queries on the DB, providing an output to the Lambda console and logs (which would then technically be sent to EC2 for a true end-to-end test). 
* This pipeline seems to be working.

## Next Steps
Our direct next steps are to: 
a) Implement tests that incorporate direct user input from EC2 to make them more comprehensive.
b) Expand the current testing scheme to account for additional means of data manipulation once/if other data storage means are added.
c) Continue testing corner cases, deliberate penetration tests, etc.

Though most of this will not change, Lorenzo and I hope to get more input from Professor Goldstein after getting his advice in class.



