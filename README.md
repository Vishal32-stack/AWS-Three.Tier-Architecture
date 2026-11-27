# Three-Tier Architecture on AWS: Student Registration App

A three-tier web application deployed on AWS. A public Nginx reverse proxy forwards traffic to a Java (Tomcat) application server in a private subnet, which stores data in a MySQL database (Amazon RDS) in the private tier.

## Architecture

```
User (Browser)
      |
      v
[ Web Tier ]   Nginx reverse proxy (EC2, public subnet)
      |  port 80 -> 8080
      v
[ App Tier ]   Apache Tomcat 9 + student.war (EC2, private subnet)
      |  port 3306
      v
[ DB Tier ]    MySQL (Amazon RDS, private subnets)
```

| Tier | Component | Subnet | Port |
|------|-----------|--------|------|
| Web | Nginx (reverse proxy) | public-subnet | 80 |
| App | Apache Tomcat 9 | private-subnet-1 | 8080 |
| DB | MySQL (RDS) | private-subnet-1 / private-subnet-2 | 3306 |

## Network Design

- **Region:** us-east-1 (N. Virginia)
- **VPC:** `3-tier vpc` (`10.0.0.0/16`)

| Subnet | AZ | CIDR | Route table |
|--------|----|------|-------------|
| public-subnet | us-east-1a | 10.0.0.0/20 | public-RT (Internet Gateway) |
| private-subnet-1 | us-east-1b | 10.0.16.0/20 | private-RT (NAT Gateway) |
| private-subnet-2 | us-east-1c | 10.0.32.0/20 | private-RT (NAT Gateway) |

![VPC resource map](<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/0dc5d8d4-d990-42ce-823f-690f5e46bb50" />
)

---

## Step-by-Step Process

### Step 1: Create the VPC
1. AWS Console -> **VPC** -> **Create VPC** -> **VPC only**.
2. Name: `3-tier vpc`, IPv4 CIDR: `10.0.0.0/16`.

### Step 2: Create the subnets
Create three subnets in `3-tier vpc`:

| Name | AZ | CIDR |
|------|----|------|
| public-subnet | us-east-1a | 10.0.0.0/20 |
| private-subnet-1 | us-east-1b | 10.0.16.0/20 |
| private-subnet-2 | us-east-1c | 10.0.32.0/20 |

### Step 3: Internet Gateway and public route table
1. Create an Internet Gateway `3-tier-IG` and **attach** it to `3-tier vpc`.
2. Create route table `public-RT` in the VPC.
3. Add route `0.0.0.0/0` -> `3-tier-IG`.
4. Associate `public-RT` with `public-subnet`.

### Step 4: NAT Gateway and private route table
1. Create a NAT Gateway `3-tier-NAT-Gateway` in **public-subnet** with a new Elastic IP.
2. Create route table `private-RT`.
3. Add route `0.0.0.0/0` -> `3-tier-NAT-Gateway`.
4. Associate `private-RT` with `private-subnet-1` and `private-subnet-2`.

### Step 5: Create the security groups

| Security group | Inbound rule | Source |
|----------------|--------------|--------|
| proxy-sg | HTTP 80 | Anywhere (0.0.0.0/0) |
| proxy-sg | SSH 22 | My IP |
| app-sg | Custom TCP 8080 | proxy-sg |
| app-sg | SSH 22 | proxy-sg |
| db-sg | MySQL/Aurora 3306 | app-sg |

### Step 6: Launch the EC2 instances
- **Proxy server:** Amazon Linux 2023, `public-subnet`, auto-assign public IP, `proxy-sg`.
- **App server:** Amazon Linux 2023, `private-subnet-1`, no public IP, `app-sg`.
- Use the same key pair (`MyKey.pem`) for both.

### Step 7: Create the database (Amazon RDS)
1. Create a **DB subnet group** with `private-subnet-1` and `private-subnet-2`.
2. Create an RDS **MySQL** instance (free tier template) in `3-tier vpc`.
3. Public access: **No**. Security group: `db-sg`.
4. Set the master username and password, and note the **endpoint**.

### Step 8: Connect to the servers
Copy the key to the proxy server from your **local machine**, then hop to the private app server:

```bash
scp -i MyKey.pem MyKey.pem ec2-user@<proxy-public-ip>:/home/ec2-user/
ssh -i MyKey.pem ec2-user@<proxy-public-ip>
chmod 400 MyKey.pem
ssh -i MyKey.pem ec2-user@<app-server-private-ip>
```

### Step 9: Create the database and table
On the app server:

```bash
sudo yum install -y mariadb105
mysql -h <rds-endpoint> -u <db-user> -p
```

Then create the database and the student table (use the SQL script from your lab guide):

```sql
CREATE DATABASE <db-name>;
USE <db-name>;
-- CREATE TABLE ... (student table from the lab script)
```

### Step 10: Install Java and Tomcat on the app server

```bash
sudo yum install java-17-amazon-corretto -y
sudo mkdir /opt/tomcat
sudo tar -xzf apache-tomcat-9.0.124.tar.gz -C /opt/tomcat --strip-components=1
```

### Step 11: Deploy the application

```bash
sudo -i
cd /opt/tomcat/webapps
curl -L -O https://github.com/Sushant123456789/Three-Tier-War-File/raw/refs/heads/main/student.war
```

Tomcat extracts the WAR automatically into `webapps/student`.

### Step 12: Add the MySQL connector and DB settings

```bash
cd /opt/tomcat/lib
curl -L -o mysql-connector.jar https://github.com/Sushant123456789/Three-Tier-War-File/raw/refs/heads/main/mysql-connector.jar
```

Add the database resource in `/opt/tomcat/conf/context.xml` inside `<Context>` (use the resource name your app expects; values below are placeholders):

```xml
<Resource name="jdbc/studentapp" auth="Container"
          type="javax.sql.DataSource"
          maxTotal="100" maxIdle="30" maxWaitMillis="10000"
          username="<db-user>" password="<db-password>"
          driverClassName="com.mysql.jdbc.Driver"
          url="jdbc:mysql://<rds-endpoint>:3306/<db-name>"/>
```

### Step 13: Start Tomcat

```bash
/opt/tomcat/bin/shutdown.sh
/opt/tomcat/bin/startup.sh
tail -f /opt/tomcat/logs/catalina.out
```

Wait for `Server startup in [...] milliseconds`. Check locally:

```bash
curl -I http://localhost:8080/student/
```

### Step 14: Configure Nginx on the proxy server

```bash
sudo yum install nginx -y
sudo vim /etc/nginx/nginx.conf
```

Inside the `server` block add:

```nginx
location / {
    proxy_pass http://<app-server-private-ip>:8080/student/;
}
```

Every directive must end with `;`. Then:

```bash
sudo nginx -t
sudo systemctl enable --now nginx
```

### Step 15: Test the application
Open `http://<proxy-public-ip>/` in a browser, fill in the form, and click **register**. Open `/viewStudents` to see the saved data.

---

## Output

**Student Registration Form**

![Student registration form](<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/5566a17e-1bcb-4e2c-a4aa-0b8a29aea435" />
)

**Students List (data read back from the database)**

![Students list](<img width="2940" height="1912" alt="image" src="https://github.com/user-attachments/assets/d14b504e-3af8-4c2d-ae6c-6065eb19452f" />
)

---

## Troubleshooting Notes

| Problem | Cause | Fix |
|---------|-------|-----|
| `nginx.service failed` | `proxy_pass` line ended with `:` instead of `;` | Fix the typo, run `sudo nginx -t` |
| `ClassNotFoundException: com.mysql.jdbc.Driver` | MySQL connector jar missing in `/opt/tomcat/lib` | Download the jar and restart Tomcat |
| `Could not resolve host: mysql-connector.jar` | Used `curl -O` with a filename | Use `curl -L -o name URL` (lowercase `-o`) |
| `scp: stat local ... No such file` | Ran `scp` inside the EC2 instance instead of on the laptop | Run `scp` from the local machine |
| Page works only at `/student` | Nginx forwarded `/` to Tomcat's ROOT app | Set `proxy_pass` to `.../student/` |

## Cost Notes and Cleanup

- Stop EC2 instances when not in use. Public IPs change after stop/start unless you use an Elastic IP.
- The NAT Gateway is billed hourly and is not free tier. Delete it and release its Elastic IP after the lab.
- Delete the RDS instance when finished.

## Tools Used

AWS (VPC, EC2, RDS, NAT Gateway, Internet Gateway), Nginx, Apache Tomcat 9, Java, MySQL, Amazon Linux 2023
