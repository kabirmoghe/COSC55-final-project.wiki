# Plan to Deploy Systems (Kabir Moghe and Lorenzo Cuellar)

Here is our plan for overall deployment (for our project as it stands currently), which outlines the step-by-step process for a corresponding cloud computing environment designed to securely store, retrieve, and rotate sensitive information using AWS Lambda and other associated AWS services. The focus of this deployment is to automate the management of database credentials, API keys, and other secrets while ensuring the environment remains secure and scalable.

### 1. **Creation of AMI Templates**
   - Hope is to standardize the EC2 instances used in the deployment.
   - **Steps:**
     1. Set up a base EC2 instance with necessary configurations, i.g. security patches, software installations, and user perms.
     2. Install and configure the AWS CLI, Node.js, etc., or any other tools required for the Lambda function's interaction with the EC2 instance.
     3. Create an AMI from the configured instance to be used in auto-scaling groups or manual deployments.

### 2. **AWS SSH Key Management Strategy**
   - Want to manage and secure access to EC2 instances.
   - **Steps:**
     1. Generate new SSH keys using the AWS Management Console or the AWS CLI.
     2. Distribute SSH keys securely to authorized users.
     3. Regularly rotate SSH keys and remove any old or unused keys (using KMS + Lambda pipeline).
     4. (Potentially implement IAM policies to restrict SSH key usage and enforce multi-factor authentication (MFA) where possible.)

### 3. **Networking Configuration**
   - Goal is to set up a secure and efficient network infrastructure.
   - **Steps:**
     1. Create a Virtual Private Cloud (VPC) with public and private subnets. 
     2. Place EC2 instances in the private subnet to limit exposure to the public internet, while the API Gateway and Lambda functions operate in the public subnet for external access.
     3. Configure a NAT Gateway in the public subnet to allow EC2 instances in the private subnet to access the internet securely.
     4. Set up VPC endpoints for services like S3 and Secrets Manager to keep traffic within the AWS network.

### 4. **Security Group Configuration**
   - Now, want to control traffic to and from AWS resources.
   - **Steps:**
     1. Create Security Groups for EC2 instances, allowing inbound SSH traffic only from specific IP addresses or CIDR blocks.
     2. Configure Security Groups for Lambda functions to restrict access to only necessary services (e.g., RDS, DynamoDB, Secrets Manager).
     3. Implement Security Group rules to enforce the principle of least privilege, allowing only required traffic and denying all others by default.
     4. Regularly review and update Security Group rules to respond to any changes in security requirements.

### 5. **Deployment of AWS Lambda Functions**
   - Next objective is to automate security functions such as secrets retrieval and rotation.
   - **Steps:**
     1. Develop Lambda functions using the appropriate runtime (e.g., Node.js, Python) to interact with AWS Secrets Manager and KMS.
     2. Configure environment variables within the Lambda functions to handle dynamic parameters securely.
     3. Set up CloudWatch and CloudTrail logging for all Lambda function invocations to ensure proper monitoring and auditing.
     4. Deploy the Lambda functions via AWS SAM or a similar deployment tool to ensure consistent and repeatable deployments.

### 6. **Secrets Management Configuration**
   - Want to allow for secure storage, retrieval, and rotation of secrets (e.g. DB creds).
   - **Steps:**
     1. Store all secrets in AWS Secrets Manager and configure automated rotation using Lambda functions.
     2. Use AWS KMS to encrypt and decrypt secrets, ensuring that they are only accessible by authorized entities.
     3. Assign IAM roles and policies to control access to Secrets Manager, ensuring only necessary services and users can retrieve secrets.
     4. Regularly audit and rotate secrets to minimize the risk of exposure.

### 7. **Integration with Databases and S3**
   - Also want to enable secure and seamless interactions between Lambda functions and backend storage.
   - **Steps:**
     1. Configure RDS and DynamoDB to store application data, ensuring that all connections use encrypted protocols (e.g., SSL/TLS).
     2. Set up IAM roles that allow Lambda functions to read and write to S3 buckets as required by the application.
     3. Implement S3 bucket policies to enforce encryption and restrict public access.
     4. Monitor access patterns and audit logs to ensure the integrity and security of stored data (GuardDuty?)

### 8. **Final Testing and Validation**
   - Lastly, would like to ensure the deployed environment functions as intended and meets all security requirements.
   - **Steps:**
     1. Perform end-to-end testing of the application, including the secure retrieval of secrets, database access, and interactions with S3.
     2. Validate that all IAM roles, policies, and Security Groups are correctly configured and enforce the principle of least privilege.
     3. Conduct a security audit using AWS Trusted Advisor and third-party tools to identify any potential vulnerabilities.
     4. Implement any necessary remediations based on the findings from testing and audits.

Overall, this tentative plan ensures a secure, scalable, and automated environment for managing sensitive info within the cloud, taking particular advantage of AWS Lambda.