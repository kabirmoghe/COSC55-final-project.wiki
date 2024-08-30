## Solution Overview
For this project, we were particularly interested in exploring secure data access, specifically the ways in which an application/interface for a company, working group, etc. could securely access data — using the corresponding credentials — without the heightened risk of compromising the those credentials and, subsequently, the data.

As such, we built an environment and solution that together allow for a user/external party to: 
1. Run their desired SQL queries from their interface *[EC2]*
2. Have that query be processed securely by a separate function *[Lambda + API Gateway]*
3. Have the query applied on the data using a secure and frequently-rotated encryption key *[Lambda + Secrets Manager + KMS + RDS]*
4. Be provided a response indicating success, errors, etc.

## Employed Infrastructure / Set-Up
As indicated in the above pipeline, there are several AWS services that each serve important roles in creating a cohesive and secure solution.
### VPC
Setting up a VPC ('cosc55-project-vpc', as we named it) was the first and one of the most significant steps in ensuring security among the individual pieces within our solution. By configuring private and public subnets that allow internal and more broad access (respectively), we could control what services are able to solely access internal components or have internet access, for example.

<img width="1213" alt="Screen Shot 2024-08-29 at 4 43 39 PM" src="https://github.com/user-attachments/assets/96348c0e-f8ac-4af8-b8ed-8bab04975760">

[*VPC Set-Up*]

Once set up, the important step was designing routes such that certain components could be private while having access to certain other services. In particular, when deploying Lambda, we realized that it would need to be private while having access to the secure database credentials stored in Secrets Manager. To do so, we had to configure the following set up to allow for that

This meant setting up a NAT gateway that allowed one of our private subnets (US East-1a) to use the gateway via to access the internet gateway, ultimately allowing it to use the AWS SDK to access the credentials (as shown later). 
<img width="1269" alt="Screen Shot 2024-08-29 at 4 44 09 PM" src="https://github.com/user-attachments/assets/58de30b2-91e3-466c-a7be-caf35ab7eb16">
[*Pipeline via NAT Gateway for internet access*]

With this in place, the next step was creating a place for data to be housed.

### RDS
Given that much of the working world uses SQL (e.g. MySQL) for database reading, writing, manipulation, etc., we opted to create an Amazon RDS Database (DB), with MySQL as its engine. This is ultimately where users in the company, group, etc. would refer to for their data, which is often sensitive, hence why they would want it to be secure in the first place.
<img width="1205" alt="Screen Shot 2024-08-29 at 4 44 42 PM" src="https://github.com/user-attachments/assets/1dc0872a-1c63-4633-9f2d-41682a81e8bf">
[*RDS Database Instance*]

Within the RDS Database, configuration involved a few things:
1. VPC Set-Up
* <img width="1215" alt="Screen Shot 2024-08-29 at 4 45 50 PM" src="https://github.com/user-attachments/assets/b8339435-1954-4984-804f-c3d34de63296">
* First, in order for the DB to be secure and allow it to be securely accessed, it had to be placed within the same VPC configured prior (specifically within the private subnets).
2. Lambda Connection
* <img width="1209" alt="Screen Shot 2024-08-29 at 4 45 02 PM" src="https://github.com/user-attachments/assets/e5feb5f1-a7d1-4cfe-9bad-0a6f6de8bde6">
* **Note that this was done later once Lambda was set up:** to to allow for seamless connection (both inbound and outbound) between the database instance and the Lambda function that would ultimately be applying queries on the data. This meant configuring a security group that allowed for this set up (i.e. 'rds-lambda-6'). 

### Secrets Manager & KMS
The crux of this project was secure data access, meaning that we sought to keep DB credentials secure. As such, we set up a KMS key via Secrets Manager, which would be rotated every day for increased security, that allows users to access the above RDS data base. 
<img width="1402" alt="Screen Shot 2024-08-29 at 4 52 35 PM" src="https://github.com/user-attachments/assets/86429c52-0d88-407b-8d0f-0ac3e4983d22">
[*Rotation information*]

The following shows the Secret's name (which is used for secure retrieval later on via Lambda) and additional info on the corresponding DB (i.e. the above RDS database):
<img width="1403" alt="Screen Shot 2024-08-29 at 4 52 08 PM" src="https://github.com/user-attachments/assets/55dee52b-d221-4060-a38b-4598c35d50b2">

Next, we began setting up the Lambda function for secure data manipulation. 

### Lambda
The environment/console for Lambda ultimately looked like the following: 
<img width="1300" alt="Screen Shot 2024-08-29 at 4 50 24 PM" src="https://github.com/user-attachments/assets/dff41b36-5b46-4605-b631-2ce9d4c39ae8">

To provide some clarity on the involved steps, the Lambda function we began setting up needed to do two things: 
1. Securely retrieve the RDS DB credentials from Secrets Manager
2. Use the credentials to apply inputted MySQL query query, returning a response

To address the first task, we placed the Lambda function within the same VPC as the RDS database ('cosc55-project-vpc'), specifically within the private subnet that was granted outbound access to the internet via the NAT Gateway we set up. This allowed the function to have access to Secrets Manager and retrieve the secret.
<img width="1080" alt="Screen Shot 2024-08-29 at 4 51 26 PM" src="https://github.com/user-attachments/assets/eda3297e-c5d9-4f22-9c25-634b67715ede">
Then, using the Boto3 client from the AWS SDK, we implemented code to securely retrieve the RDS DB credentials: 


[For complete code, see [lambda_function.py](https://github.com/kabirmoghe/COSC55-final-project/blob/main/lambda_function.py)]
```
    ### Retrieving DB credentials
    
    # Secret name
    secret_name = "rds!db-bd1e6aca-590d-4ac8-b748-2dc4b22e331b"
    region_name = "us-east-1"

    # Create a Secrets Manager client to retrieve secret 
    print("Creating Secrets Manager client")
    session = boto3.session.Session()
    client = session.client(
        service_name='secretsmanager',
        region_name=region_name
    )

    try:
        get_secret_value_response = client.get_secret_value(SecretId=secret_name)
        secret = get_secret_value_response['SecretString']
        print(f"Retrieved secret {secret}")

        # Parse the secret string (assuming it's in JSON format)
        db_credentials = json.loads(secret)
        db_host = "cosc55-project-instance.cbltjuc2kpbl.us-east-1.rds.amazonaws.com"
        db_user = db_credentials['username']
        db_password = db_credentials['password']
        db_port = 3306  # MySQL default port
        
    except ClientError as e:
        print(f"Error retrieving secret: {e}")
        return {
            'statusCode': 500,
            'body': json.dumps(f"Error retrieving secret: {e}")
        }
    except json.JSONDecodeError as e:
        print(f"Error parsing secret JSON: {e}")
        return {
            'statusCode': 500,
            'body': json.dumps('Error parsing secret JSON.')
        }

```

To address the second task of applying a SQL query to the RDS database, we used the 'pymysql' library within Python to connect to the RDS database, apply the query, and output a response. We first implemented code to connect to the client, did some query validation to avoid blatantly incorrect/invalid queries (and hopefully prevent some SQL injection, though this was not the focus of our project), and then actually used the query at hand as follows:

[For complete code, see [lambda_function.py](https://github.com/kabirmoghe/COSC55-final-project/blob/main/lambda_function.py)]
```
    ### Connecting to RDS MySQL DB
    
    # Current DB name
    demo_db_name = "demo_company_info"

    # Establish a connection to the MySQL database
    print("Establishing connection")
    
    try:
        connection = pymysql.connect(
            host=db_host,
            user=db_user,
            password=db_password,
            database=demo_db_name,
            port=db_port,
            connect_timeout=5
        )
    except pymysql.MySQLError as e:
        print(f"Error connecting to the MySQL database: {e}")
        return {
            'statusCode': 500,
            'body': json.dumps(f"Error connecting to the MySQL database: {e}")
        }
    
    ### Applying SQL query to RDS DB and returning response
    # SEE FILE ABOVE FOR COMPLETE CODE
```

With all this in place, we had a Lambda function that could receive and validate a query (via the 'event' input), retrieve secure DB credentials from Secrets Manager, and then apply the query the query to the data to provide the initial user a response.

However, a big portion of the set up was creating a trigger that would actually "set off" the Lambda function. For the purpose of our project, we chose to use EC2 to simulate a company/internal user (discussed in more detail later). As such, we needed to configure our environment such that EC2 user input would trigger Lambda, which would do all of the work they desired with their query and the data.

### API Gateway
The penultimate step in configuring the solution, as alluded to above, was creating a trigger for Lambda. Using API Gateway, we did just that, creating the following API with an endpoint that would receive input and pass it to our Lambda function:
<img width="1211" alt="Screen Shot 2024-08-29 at 5 00 07 PM" src="https://github.com/user-attachments/assets/180e59f4-1f7f-4557-9c11-9adb9c8baaee">
<img width="1212" alt="Screen Shot 2024-08-29 at 5 00 22 PM" src="https://github.com/user-attachments/assets/43b1464f-8762-497a-bed1-3bb362f8da23">

With this in place, we had the following trigger in place, that is an endpoint via which a POST request could be made to Lambda with certain query-related information, after which Lambda would be able to retrieve credentials, apply the query, etc.
<img width="1319" alt="Screen Shot 2024-08-29 at 4 48 51 PM" src="https://github.com/user-attachments/assets/6e5a488a-67af-4571-9d82-20f7bae6515d">

### EC2
Finally, we set up a Linux EC2 instance that would simulate real-world users seeking to access their internal data via secure channels. 
<img width="1269" alt="Screen Shot 2024-08-29 at 4 58 13 PM" src="https://github.com/user-attachments/assets/556cf0c8-bee5-4045-86d7-45627ce60e4d">

First, within the instance, we created a Python script that receives a single argument for the user's MySQL query. 

<img width="355" alt="Screen Shot 2024-08-29 at 4 56 59 PM" src="https://github.com/user-attachments/assets/3b7b7043-b915-4be6-8c15-a6329470786e">


The script, which contains the API endpoint to trigger the Lambda function discussed earlier, then sends the query via a request to Lambda. From there, Lambda does each step in its own process (retrieving credentials, etc.) and returns the response after applying the query (e.g. the actual data if it was a READ/SELECT query). We allowed for all CRUD processes (as discussed in class) within this solution, allowing users to input INSERT, SELECT, UPDATE, and DELETE queries via their EC2 command prompt.

[For complete code, see [execute_query.py](https://github.com/kabirmoghe/COSC55-final-project/blob/main/execute_query.py)]
```
import requests
import json
import argparse
# Define the API Gateway endpoint URL
API_GATEWAY_URL = 'https://5c91p08g7b.execute-api.us-east-1.amazonaws.com/prod/execute-sql'
# Define the SQL query
parser = argparse.ArgumentParser(description='Execute SQL query via API Gateway and Lambda.')
parser.add_argument('sql_query', type=str, help='The SQL query to execute')
args = parser.parse_args()
sql_query = args.sql_query
# Create the request payload
payload = {
    "sql_query": sql_query
}
try:
    # Send the POST request to the API Gateway
    print(f"Applying query '{sql_query}' ...")
    response = requests.post(API_GATEWAY_URL, json=payload)
    
    # Check if the request was successful
    if response.status_code == 200:
        # Print the JSON response from the Lambda function
        print(f"--\nResponse:\n")
        response_str = json.dumps(response.json(), indent=4)
        print(eval(response_str))
    else:
        print(f"Failed to execute query. Status code: {response.status_code}")
        print(response.text)
except requests.exceptions.RequestException as e:
    print(f"An error occurred: {e}")
```

## Timeline & Planning
1. Week 1
* The majority of week 1 went into setting up/configuring the VPC/subnets
* Ran into issues with access, ultimately figured out how to debug with route tables and gateways
* Referred to a lot of resources on VPCs, RDS, and NAT
2. Week 2
* We spent time realizing that RDS was configured incorrectly
* Realized that we should be configuring instances rather than clusters
3. Week 3
* With RDS + KMS + Lambda working, much week went into determining how to set up the trigger and configure Lambda for relatively secure access via EC2/web app
* Spent some time with Flask but found it not to be worth it for our use case
* Configured the script to connect via API Gateway and began running tests
* Added additional safeguards and error testing for queries