# Milestone 1
## Topic of Choice
For this project, we will explore the **automation of security functions with Lambda**. In particular, this will likely entail a deep-dive into the way in which we/others can use AWS Lambda to automate security measures like threat detection, compliance checks, etc. Automation comes into play by minimizing the time and effort one may have otherwise needed in order to manually manage security.
## Relevant AWS Services
For this project, here are some of the relevant AWS services that we'd need to consider/use:
* AWS Lambda: obviously, we'd use Lambda, specifically to run code that responds to specific events (e.g. changes in data on S3, DynamoDB, particular API calls)
* AWS Config: we'd explore how Config works in conjunction with Lambda to provide compliance checks and (automatically) remediate resources that don't meet compliance.
* Amazon GuardDuty: as an important security tool within the AWS environment, GuardDuty would help do things like triggering Lambda functions to provide automated responses to detected threats.
## Relevant Resources/References