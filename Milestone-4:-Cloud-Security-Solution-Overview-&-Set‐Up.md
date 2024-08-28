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

<img width="1213" alt="Screen Shot 2024-08-29 at 4 43 39 PM" src="https://github.com/user-attachments/assets/da3e1c38-af40-4f09-84f3-e553bf8a7459">  

[*VPC Set-Up*]

Once set up, the important step was designing routes such that certain components could be private while having access to certain other services. In particular, when deploying Lambda, we realized that it would need to be private while having access to the secure database credentials stored in Secrets Manager. To do so, we had to configure the following set up to allow for that

This meant setting up a NAT gateway that allowed one of our private subnets (US East-1a) to use the gateway via to access the internet gateway, ultimately allowing it to use the AWS SDK to access the credentials (as shown later). 
<img width="1269" alt="Screen Shot 2024-08-29 at 4 44 09 PM" src="https://github.com/user-attachments/assets/5859e7af-aae3-4653-aaee-35b487ff017c">
[*Pipeline via NAT Gateway for internet access*]

With this in place, the next step was creating a place for data to be housed.

### RDS
Given that much of the working world uses SQL (e.g. MySQL) for database reading, writing, manipulation, etc., we opted to create an Amazon RDS Database (DB), with MySQL as its engine. This is ultimately where users in the company, group, etc. would refer to for their data, which is often sensitive, hence why they would want it to be secure in the first place.
<img width="1215" alt="Screen Shot 2024-08-29 at 4 45 50 PM" src="https://github.com/user-attachments/assets/1b19a2ac-def5-4a87-9e33-43556bde2691">
[*RDS Database Instance*]

Within the RDS Database, configuration involved a few things:
1. VPC Set-Up
* <img width="1215" alt="Screen Shot 2024-08-29 at 4 45 50 PM" src="https://github.com/user-attachments/assets/58f70e7e-aafa-4d7f-88cd-e7f0ff365d9c">
* First, in order for the DB to be secure and allow it to be securely accessed, it had to be placed within the same VPC configured prior (specifically within the private subnets).
2. Lambda Connection
* <img width="1209" alt="Screen Shot 2024-08-29 at 4 45 02 PM" src="https://github.com/user-attachments/assets/c3f37cc1-7469-443e-bccd-b172e3427017">
* **Note that this was done later once Lambda was set up:** to to allow for seamless connection (both inbound and outbound) between the database instance and the Lambda function that would ultimately be applying queries on the data. This meant configuring a security group that allowed for this set up (i.e. 'rds-lambda-6'). 

### Secrets Manager & KMS
The crux of this project was secure data access, meaning that we sought to keep DB credentials secure. As such, we set up a KMS key via Secrets Manager, which would be rotated every day for increased security, that allows users to access the above RDS data base. 
<img width="1402" alt="Screen Shot 2024-08-29 at 4 52 35 PM" src="https://github.com/user-attachments/assets/ba98f023-32dc-4669-a11f-9eb89659ef97">
[*Rotation information*]

The following shows the Secret's name (which is used for secure retrieval later on via Lambda) and additional info on the corresponding DB (i.e. the above RDS database):
<img width="1403" alt="Screen Shot 2024-08-29 at 4 52 08 PM" src="https://github.com/user-attachments/assets/af6e09b6-1832-4b9b-936e-69c7576156ab">

Next, we began setting up the Lambda function for secure data manipulation. 

### Lambda
The environment/console for Lambda ultimately looked like the following: 
<img width="1300" alt="Screen Shot 2024-08-29 at 4 50 24 PM" src="https://github.com/user-attachments/assets/3f00c2c3-8c77-4185-a176-47b781f16bd4">

To provide some clarity on the involved steps, the Lambda function we began setting up needed to do two things: 
1. Securely retrieve the RDS DB credentials from Secrets Manager
2. Use the credentials to apply inputted MySQL query query, returning a response

To address the first task, we placed the Lambda function within the same VPC as the RDS database ('cosc55-project-vpc'), specifically within the private subnet that was granted outbound access to the internet via the NAT Gateway we set up. This allowed the function to have access to Secrets Manager and retrieve the secret.
<img width="1080" alt="Screen Shot 2024-08-29 at 4 51 26 PM" src="https://github.com/user-attachments/assets/71514e8b-a801-4fec-9d08-d755651fbdb9">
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
<img width="1211" alt="Screen Shot 2024-08-29 at 5 00 07 PM" src="https://github.com/user-attachments/assets/dc8372d4-56b0-4880-baca-d341345ad0e9">
<img width="1212" alt="Screen Shot 2024-08-29 at 5 00 22 PM" src="https://github.com/user-attachments/assets/d6a0c241-f997-4faf-9083-e709f4ef80e8">

With this in place, we had the following trigger in place, that is an endpoint via which a POST request could be made to Lambda with certain query-related information, after which Lambda would be able to retrieve credentials, apply the query, etc.
<img width="1319" alt="Screen Shot 2024-08-29 at 4 48 51 PM" src="https://github.com/user-attachments/assets/f1a1c531-efd0-4d48-855b-ff6ec792802a">

### EC2
Finally, we set up a Linux EC2 instance that would simulate real-world users seeking to access their internal data via secure channels. 
<img width="1269" alt="Screen Shot 2024-08-29 at 4 58 13 PM" src="https://github.com/user-attachments/assets/7b56b86a-7ba1-4149-9bff-f2e060ebab0d">

First, within the instance, we created a Python script that receives a single argument for the user's MySQL query. 
<img width="355" alt="Screen Shot 2024-08-29 at 4 56 59 PM" src="https://github.com/user-attachments/assets/f9e55c02-4851-4f1f-8798-e5781ce39ed5">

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

## Complete Pipeline

### Visualized Pipeline
![Kabir Moghe, Lorenzo Cuellar - COSC55 Final Project Milestone 4 Diagram](https://github.com/user-attachments/assets/e8072d64-d273-4301-aee9-42486030d160)

As outlined above and discussed at the start, the overall pipeline is as follows: 
1. User inputs SQL query from their interface on EC2
2. Query is sent via POST request through API Gateway to Lambda
3. Lambda validates the query, retrieves DB credentials, connects to the corresponding DB, and applies the query.
4. User is provided a response with details on success, errors, etc.

### Testing
We tested the robustness of this pipeline in a multitude of ways. After hardcoding queries onto Lambda, we SSHd into our EC2 instance and began testing queries from the command prompt. Note that while our solution supports additional MySQL queries beyond just those corresponding to CRUD, we figured that the latter were the most relevant and useful to showcase. It is important to note that our solution allows for each of the following use cases without the users actually needing data base credentials, which is the whole point of our project.

#### Secure Data Reading/Selection (and Confirmed Connection to DB & Table)
* The following demonstrates using the Python script on the EC2 instance to read 'employees' table within the 'demo-company-info' database on RDS (which we previously created). As described, the script inputs the query, passes it to Lambda via API Gateway, and is then returned a response after applying the query to the DB.
<img width="582" alt="Screen Shot 2024-08-29 at 4 31 44 PM" src="https://github.com/user-attachments/assets/d2ae1059-98e2-4921-89df-7090f2004986">

As seen above, the output shows what query is being applied (i.e. a SELECT query to read everything from the above table), as well as the corresponding data (specific to SELECT queries).

#### Secure Data Creation/Insertion
* Next, we tested data creation via an INSERT query, which is applied via the same process as the SELECT query. The following input/output shows that 1 row has been modified via the insertion.
<img width="1097" alt="Screen Shot 2024-08-29 at 4 33 02 PM" src="https://github.com/user-attachments/assets/a86854b1-a938-40f2-b0a8-15ad53cca39f">

* To display the modified data, we can again use a SELECT query via the CLI, which indeed shows the inserted data on 'Kabir Moghe' (perhaps a potential user, employee, customer, etc.):
<img width="790" alt="Screen Shot 2024-08-29 at 4 33 09 PM" src="https://github.com/user-attachments/assets/e11b6ce3-a6d1-4efa-9c4a-f0d4e215cb2a">

* We can continue adding data as follows, this time with info on 'Lorenzo Cuellar':
<img width="1126" alt="Screen Shot 2024-08-29 at 4 34 39 PM" src="https://github.com/user-attachments/assets/05580912-7794-4ce9-a41f-bba1bf361410">

* Again, we can view the updates using a SELECT query:
<img width="816" alt="Screen Shot 2024-08-29 at 4 34 48 PM" src="https://github.com/user-attachments/assets/4e52da5e-49ec-4bcf-9c00-5a55099d0bb8">

#### Secure Data Updating
* We additionally demonstrated the solution's data updating capabilities, testing the following query to update 'Lorenzo Cuellar's information:
<img width="1148" alt="Screen Shot 2024-08-29 at 4 37 19 PM" src="https://github.com/user-attachments/assets/6f6ffbaf-3c94-4627-b8b7-5def760ac9d2">

* We displayed the updates using SELECT once again, which shows the new position, salary, etc. we altered from our query:
<img width="863" alt="Screen Shot 2024-08-29 at 4 37 40 PM" src="https://github.com/user-attachments/assets/a40da87b-5634-4674-80ea-af643f4e40ec">

#### User Data Deletion
* To demonstrate deletion, we emulated a common use case with a potential new intern. If an intern enters one month and leaves the next, it is important for users/managers to be able to update the data correspondingly by deleting the intern's information. As such, we can first add an intern named 'John Smith' using INSERT:
<img width="1099" alt="Screen Shot 2024-08-29 at 4 38 27 PM" src="https://github.com/user-attachments/assets/253d1597-4a45-47f9-907c-f71e313053e9">

* The data has clearly been updated as shown via SELECT:
<img width="863" alt="Screen Shot 2024-08-29 at 4 40 13 PM" src="https://github.com/user-attachments/assets/16c4fa90-09cb-4ed8-9852-0f1d3ba38f2d">

* We can then showcase deletion with the following DELETE query (which shows that a row has been affected, i.e. deleted):
<img width="750" alt="Screen Shot 2024-08-29 at 4 40 27 PM" src="https://github.com/user-attachments/assets/cc8d0054-617e-48d5-97d7-7652b60a06ab">

* Finally, we show that the intern's row is no longer present with SELECT:
<img width="864" alt="Screen Shot 2024-08-29 at 4 40 41 PM" src="https://github.com/user-attachments/assets/3ea0b70f-a803-4ee8-8561-5e2eefbcb860">

#### Error Checking and Prevention
From the command line, thanks to our configuration of the Lambda code, user queries are parsed, and error-riddled output is returned as well. As such, the responses to the following showcase the solution's error coverage:

* This query contains a typo with SELECT, and the response shows that there was indeed a problem with the query.
<img width="575" alt="Screen Shot 2024-08-29 at 4 40 58 PM" src="https://github.com/user-attachments/assets/150742b7-2835-4f63-91e7-593c5fdf5e6b">

* This next query contains a nonexistent column, with output that suggests this.
<img width="1421" alt="Screen Shot 2024-08-29 at 4 41 23 PM" src="https://github.com/user-attachments/assets/8f136a93-4e18-4608-b4b7-9333a374fc23">

### Takeaways
All in all, as shown via the above testing, the solution allows for a variety of data manipulation queries via MySQL, with safeguards in place for "bad" input, without the need for hardcoded credentials within the user's environment. This prevents a malicious individual from potentially getting credentials, circumventing the intended pipeline, and getting access to sensitive information within the database.

## References
Please see <> for our complete list of references, detailed by how they were used/were relevant to our research and implementation.