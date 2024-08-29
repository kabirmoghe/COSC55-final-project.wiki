# Solution Demonstration + Testing

## Visualized Pipeline
![Kabir Moghe, Lorenzo Cuellar - COSC55 Final Project Milestone 4 Diagram](https://github.com/user-attachments/assets/e8072d64-d273-4301-aee9-42486030d160)

As outlined above, the overall pipeline is as follows: 
1. User inputs SQL query from their interface on EC2
2. Query is sent via POST request through API Gateway to Lambda
3. Lambda validates the query, retrieves DB credentials, connects to the corresponding DB, and applies the query.
4. User is provided a response with details on success, errors, etc.

## Testing
We tested the robustness of this pipeline in a multitude of ways. After hardcoding queries onto Lambda, we SSHd into our EC2 instance and began testing queries from the command prompt. Note that while our solution supports additional MySQL queries beyond just those corresponding to CRUD, we figured that the latter were the most relevant and useful to showcase. It is important to note that our solution allows for each of the following use cases without the users actually needing data base credentials, which is the whole point of our project.

### Secure Data Reading/Selection (and Confirmed Connection to DB & Table)
* The following demonstrates using the Python script on the EC2 instance to read 'employees' table within the 'demo-company-info' database on RDS (which we previously created). As described, the script inputs the query, passes it to Lambda via API Gateway, and is then returned a response after applying the query to the DB.
<img width="582" alt="Screen Shot 2024-08-29 at 4 31 44 PM" src="https://github.com/user-attachments/assets/d2ae1059-98e2-4921-89df-7090f2004986">

As seen above, the output shows what query is being applied (i.e. a SELECT query to read everything from the above table), as well as the corresponding data (specific to SELECT queries).

### Secure Data Creation/Insertion
* Next, we tested data creation via an INSERT query, which is applied via the same process as the SELECT query. The following input/output shows that 1 row has been modified via the insertion.
<img width="1097" alt="Screen Shot 2024-08-29 at 4 33 02 PM" src="https://github.com/user-attachments/assets/a86854b1-a938-40f2-b0a8-15ad53cca39f">

* To display the modified data, we can again use a SELECT query via the CLI, which indeed shows the inserted data on 'Kabir Moghe' (perhaps a potential user, employee, customer, etc.):
<img width="790" alt="Screen Shot 2024-08-29 at 4 33 09 PM" src="https://github.com/user-attachments/assets/e11b6ce3-a6d1-4efa-9c4a-f0d4e215cb2a">

* We can continue adding data as follows, this time with info on 'Lorenzo Cuellar':
<img width="1126" alt="Screen Shot 2024-08-29 at 4 34 39 PM" src="https://github.com/user-attachments/assets/05580912-7794-4ce9-a41f-bba1bf361410">

* Again, we can view the updates using a SELECT query:
<img width="816" alt="Screen Shot 2024-08-29 at 4 34 48 PM" src="https://github.com/user-attachments/assets/4e52da5e-49ec-4bcf-9c00-5a55099d0bb8">

### Secure Data Updating
* We additionally demonstrated the solution's data updating capabilities, testing the following query to update 'Lorenzo Cuellar's information:
<img width="1148" alt="Screen Shot 2024-08-29 at 4 37 19 PM" src="https://github.com/user-attachments/assets/6f6ffbaf-3c94-4627-b8b7-5def760ac9d2">

* We displayed the updates using SELECT once again, which shows the new position, salary, etc. we altered from our query:
<img width="863" alt="Screen Shot 2024-08-29 at 4 37 40 PM" src="https://github.com/user-attachments/assets/a40da87b-5634-4674-80ea-af643f4e40ec">

### User Data Deletion
* To demonstrate deletion, we emulated a common use case with a potential new intern. If an intern enters one month and leaves the next, it is important for users/managers to be able to update the data correspondingly by deleting the intern's information. As such, we can first add an intern named 'John Smith' using INSERT:
<img width="1099" alt="Screen Shot 2024-08-29 at 4 38 27 PM" src="https://github.com/user-attachments/assets/253d1597-4a45-47f9-907c-f71e313053e9">

* The data has clearly been updated as shown via SELECT:
<img width="863" alt="Screen Shot 2024-08-29 at 4 40 13 PM" src="https://github.com/user-attachments/assets/16c4fa90-09cb-4ed8-9852-0f1d3ba38f2d">

* We can then showcase deletion with the following DELETE query (which shows that a row has been affected, i.e. deleted):
<img width="750" alt="Screen Shot 2024-08-29 at 4 40 27 PM" src="https://github.com/user-attachments/assets/cc8d0054-617e-48d5-97d7-7652b60a06ab">

* Finally, we show that the intern's row is no longer present with SELECT:
<img width="864" alt="Screen Shot 2024-08-29 at 4 40 41 PM" src="https://github.com/user-attachments/assets/3ea0b70f-a803-4ee8-8561-5e2eefbcb860">

### Error Checking and Prevention
From the command line, thanks to our configuration of the Lambda code, user queries are parsed, and error-riddled output is returned as well. As such, the responses to the following showcase the solution's error coverage:

* This query contains a typo with SELECT, and the response shows that there was indeed a problem with the query.
<img width="575" alt="Screen Shot 2024-08-29 at 4 40 58 PM" src="https://github.com/user-attachments/assets/150742b7-2835-4f63-91e7-593c5fdf5e6b">

* This next query contains a nonexistent column, with output that suggests this.
<img width="1421" alt="Screen Shot 2024-08-29 at 4 41 23 PM" src="https://github.com/user-attachments/assets/8f136a93-4e18-4608-b4b7-9333a374fc23">

## Takeaways
All in all, as shown via the above testing, the solution allows for a variety of data manipulation queries via MySQL, with safeguards in place for "bad" input, without the need for hardcoded credentials within the user's environment. This prevents a malicious individual from potentially getting credentials, circumventing the intended pipeline, and getting access to sensitive information within the database.