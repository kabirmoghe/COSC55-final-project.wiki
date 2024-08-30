# Solution Demonstration + Testing

## Visualized Pipeline
![Kabir Moghe, Lorenzo Cuellar - COSC55 Final Project Milestone 4 Diagram](https://github.com/user-attachments/assets/469f8068-ba8e-457e-a1b1-b4af3a96c71b)

As outlined above, the overall pipeline is as follows: 
1. User inputs SQL query from their interface on EC2
2. Query is sent via POST request through API Gateway to Lambda
3. Lambda validates the query, retrieves DB credentials, connects to the corresponding DB, and applies the query.
4. User is provided a response with details on success, errors, etc.

## Testing
We tested the robustness of this pipeline in a multitude of ways. After hardcoding queries onto Lambda, we SSHd into our EC2 instance and began testing queries from the command prompt. Note that while our solution supports additional MySQL queries beyond just those corresponding to CRUD, we figured that the latter were the most relevant and useful to showcase. It is important to note that our solution allows for each of the following use cases without the users actually needing data base credentials, which is the whole point of our project.

### Secure Data Reading/Selection (and Confirmed Connection to DB & Table)
* The following demonstrates using the Python script on the EC2 instance to read 'employees' table within the 'demo-company-info' database on RDS (which we previously created). As described, the script inputs the query, passes it to Lambda via API Gateway, and is then returned a response after applying the query to the DB.
<img width="582" alt="Screen Shot 2024-08-29 at 4 31 44 PM" src="https://github.com/user-attachments/assets/528ffd05-5bd7-4280-b00b-580166e0c5b3">

As seen above, the output shows what query is being applied (i.e. a SELECT query to read everything from the above table), as well as the corresponding data (specific to SELECT queries).

### Secure Data Creation/Insertion
* Next, we tested data creation via an INSERT query, which is applied via the same process as the SELECT query. The following input/output shows that 1 row has been modified via the insertion.
<img width="1097" alt="Screen Shot 2024-08-29 at 4 33 02 PM" src="https://github.com/user-attachments/assets/d2cf208b-cc2a-4df8-8a03-537b09857c84">

* To display the modified data, we can again use a SELECT query via the CLI, which indeed shows the inserted data on 'Kabir Moghe' (perhaps a potential user, employee, customer, etc.):
<img width="790" alt="Screen Shot 2024-08-29 at 4 33 09 PM" src="https://github.com/user-attachments/assets/264b04dd-25bf-4092-85a4-c0cbd08980bd">

* We can continue adding data as follows, this time with info on 'Lorenzo Cuellar':
<img width="1126" alt="Screen Shot 2024-08-29 at 4 34 39 PM" src="https://github.com/user-attachments/assets/195da09d-16c8-4866-9007-0686cdf70df1">

* Again, we can view the updates using a SELECT query:
<img width="816" alt="Screen Shot 2024-08-29 at 4 34 48 PM" src="https://github.com/user-attachments/assets/af284b26-0dec-446f-a92c-f5b26b4769e4">

### Secure Data Updating
* We additionally demonstrated the solution's data updating capabilities, testing the following query to update 'Lorenzo Cuellar's information:
<img width="1148" alt="Screen Shot 2024-08-29 at 4 37 19 PM" src="https://github.com/user-attachments/assets/8f77eb2c-df3e-471c-aea6-d9cbb06b81c0">

* We displayed the updates using SELECT once again, which shows the new position, salary, etc. we altered from our query:
<img width="863" alt="Screen Shot 2024-08-29 at 4 37 40 PM" src="https://github.com/user-attachments/assets/c8ed2f56-90cd-45e1-b2c8-79e998dc5586">

### User Data Deletion
* To demonstrate deletion, we emulated a common use case with a potential new intern. If an intern enters one month and leaves the next, it is important for users/managers to be able to update the data correspondingly by deleting the intern's information. As such, we can first add an intern named 'John Smith' using INSERT:
<img width="1099" alt="Screen Shot 2024-08-29 at 4 38 27 PM" src="https://github.com/user-attachments/assets/8422208b-5a0e-41d0-92d7-31f23620c434">

* The data has clearly been updated as shown via SELECT:
<img width="863" alt="Screen Shot 2024-08-29 at 4 40 13 PM" src="https://github.com/user-attachments/assets/b3e71715-88b9-48a4-9b07-a5a818135c0c">

* We can then showcase deletion with the following DELETE query (which shows that a row has been affected, i.e. deleted):
<img width="750" alt="Screen Shot 2024-08-29 at 4 40 27 PM" src="https://github.com/user-attachments/assets/0238a908-6add-4eb1-9121-d818c9ac8d5a">

* Finally, we show that the intern's row is no longer present with SELECT:
<img width="864" alt="Screen Shot 2024-08-29 at 4 40 41 PM" src="https://github.com/user-attachments/assets/4d10078d-684d-40af-a9c1-6d872f4be79e">

### Error Checking and Prevention
From the command line, thanks to our configuration of the Lambda code, user queries are parsed, and error-riddled output is returned as well. As such, the responses to the following showcase the solution's error coverage:

* This query contains a typo with SELECT, and the response shows that there was indeed a problem with the query.
<img width="575" alt="Screen Shot 2024-08-29 at 4 40 58 PM" src="https://github.com/user-attachments/assets/5f028304-cba6-4ce3-9708-7abfbafcedec">

* This next query contains a nonexistent column, with output that suggests this.
<img width="1421" alt="Screen Shot 2024-08-29 at 4 41 23 PM" src="https://github.com/user-attachments/assets/43ff68e9-04c1-4561-aebe-3204f601f12b">

## Takeaways
All in all, as shown via the above testing, the solution allows for a variety of data manipulation queries via MySQL, with safeguards in place for "bad" input, without the need for hardcoded credentials within the user's environment. This prevents a malicious individual from potentially getting credentials, circumventing the intended pipeline, and getting access to sensitive information within the database.