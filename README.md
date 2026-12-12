Three-Tier Architecture Project Steps :

1. Created a VPC

2. Created Subnets
 Subnets for Web Server
 Subnets for App Server
 Subnets for Database

3. Created Route Tables
Public Route Table: Connects with Internet Gateway and 2 public subnets.

Private Route Table: Created Private Route table for each subnet and Mapped Nat Gateway from each Availability zone for High Availability

4. Created 3 Security Groups

WebServer-SG: Allows SSH (ALL), HTTP (ALL), HTTPS (ALL).

AppServer-SG: Allows 5000 from WebServer-SG, SSH from WebServer-SG, 80 from WebServer-SG, 443 from WebServer-SG.

DB-SG: Allows 3306 from AppServer-SG.

5. Created Route 53 (R53) Hosted Zone
Created a Hosted Zone for a domain name.

Mapped R53 NameServer with your Domain Service Provider.

6. Validate ACM with R53
Requested a Certificate for the domain name.

Created a NAME record in R53 from ACM to validate your domain ownership.

7. Created RDS
Created a DB Subnet group at 2 subnets.

Created a MySQL DB in a private subnet with DB-SG.

8. Created Web Server EC2
Launched an EC2 instance in the public subnet with WebServer-SG.

9. Created App Server EC2
Launched an EC2 instance in the private subnet with AppServer-SG.

10. Command to Login to App Server

vi aws-key-pem.pem
chmod 400 aws-key-pem.pem
ssh -i aws-key-pem.pem ec2-user@10.0.4.162

11. Setup Database

sudo yum install mysql -y
mysql -h ytdb.cpk8oagkgyaz.ap-south-1.rds.amazonaws.com -P 3306 -u admin -p

Provided queries from commands.sql file to create DB, tables, and insert data into the table.

12. Setup App Server

sudo yum install python3 python3-pip -y
pip3 install flask flask-mysql-connector flask-cors
vi app.py

nohup python3 app.py > output.log 2>&1 &
ps -ef | grep app.py

cat output.log 
curl http://10.0.3.47:5000/login

13. Setup Web Server

sudo yum install httpd -y
sudo service httpd startcd /var/www/html/
touch index.html script.js styles.css

14. Created Application Load Balancer (ALB)

Created Backend Target Group for App Server EC2 with:
oPort: 5000
oHealth Check Path: /login

Created Backend Load Balancer in the public subnet with:
oListener Port: 80
oTarget Group

Created Frontend Target Group for Web Server EC2 with:
oPort: 80
oHealth Check Path: /

Created Frontend Load Balancer in the public subnet with:
oListener Port: 80
oTarget Group

15. Configured Route 53 to Load Balancer
Created an A record with alias pointing to the Frontend Load Balancer.

16. Attached ACM Certificate to Load Balancer
