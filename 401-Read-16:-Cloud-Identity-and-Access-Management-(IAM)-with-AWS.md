## 1. Capital One breach attack commands: 

The attacker for the known Capital One breach employed three commands to execute the attack: 

- `http://169.254.169.254/iam/security-credentials/*****-WAF-Role`: This command was used to access the instance metadata, specifically targeting the security credentials. It allowed the attacker to gain insights into the WAF (Web Application Firewall) role, potentially exposing sensitive information. 

After which, the attacker was able to acquire a full set of temporary credentials with

`{`

`AccessKeyId: "<access key>",`

`SecretAccessKey: "<secret key>",`

`}`

- `aws s3 ls`: With this command, the attacker listed all the buckets within the AWS S3 (Simple Storage Service) service, seeking to identify any vulnerable or misconfigured buckets that could be exploited. 

- `aws s3 sync s3://somebucket`: This command initiated a synchronization process, copying data from the S3 bucket "somebucket" to a local directory. It indicates that the attacker successfully identified a vulnerable bucket and proceeded to exfiltrate its contents, potentially compromising sensitive data.

## 2. What misconfiguration of AWS components allowed the attacker to access sensitive data?

The attack was made possible by a misconfigured WAF (web application firewall) within the AWS environment. 

## 3. What are two of the AWS Governance practices that could have prevented such attack?

Here are two effective AWS Governance practices that could have potentially mitigated this attack:
- Regularly review and scrutinize all access paths and permissions associated with human identities and non-human identities (such as EC2 instances) that have access to data storage services like S3 buckets. Employ Cloud Infrastructure Entitlement Management (CIEM) solutions to automate the identification and remediation of over-privileged identities and overexposed data.
- Utilize AWS services such as CloudTrail, CloudWatch, and AWS Lambda to monitor and automate responses to specific actions performed on S3 resources. This enables real-time visibility and control over activities related to sensitive data.