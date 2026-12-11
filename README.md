# AWS-CloudFormation-Lab
# AWS CloudFormation Lab — EC2 Provisioning & Web Server Setup via UserData

This hands-on lab demonstrates **Infrastructure as Code (IaC)** using **AWS CloudFormation** in **US East (N. Virginia) (`us-east-1`)**[cite: 4, 7, 10]. Instead of manually provisioning resources in the AWS Console, a YAML template (`lab.yaml`) creates an Amazon Linux 2023 EC2 instance (`t3.micro`), dynamically resolves the latest AMI via **AWS SSM Parameter Store**, installs and starts `httpd` on boot via `UserData`, and exposes the `InstanceId` and `PublicIP` in **Stack Outputs**[cite: 6, 7, 9, 10].

---

## Lab Overview

* **Service:** AWS CloudFormation (`us-east-1`)[cite: 4, 7]
* **Stack Name:** `Cloud-Formation-Lab`[cite: 7]
* **Template File:** `lab.yaml`[cite: 6]
* **Parameters:** `InstanceType` (`t3.micro`) and `LatestAmiId` (`/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64`)[cite: 7]
* **Resources Provisioned:** EC2 Instance (`MyEC2`)[cite: 8, 12]
* **Outputs:** `InstanceId` (`i-0b8ee03bbb971517c`) and `PublicIP` (`54.80.131.182`)[cite: 9]

---

## Step-by-Step Lab Walkthrough

### 1. Open AWS CloudFormation & Stacks Console
Navigated to **AWS CloudFormation** and opened the **Stacks** console in `us-east-1` to start stack creation[cite: 4, 5].

### 2. Choose & Upload YAML Template (`lab.yaml`)
Selected **Choose an existing template**, uploaded `lab.yaml`, and let CloudFormation generate the staging S3 template URL[cite: 5, 6].

### 3. Configure Stack Name & Parameters
Entered `Cloud-Formation-Lab` as the stack name, kept `InstanceType` set to `t3.micro`, and used SSM Parameter Store (`LatestAmiId`) to fetch the latest Amazon Linux 2023 AMI dynamically[cite: 7].

### 4. Track Creation Events & Check Stack Outputs
Monitored stack creation events (`CREATE_IN_PROGRESS` / `CONFIGURATION_COMPLETE`) until the stack reached `CREATE_COMPLETE`, then retrieved `InstanceId` and `PublicIP` from the **Outputs** tab[cite: 8, 9, 11].

### 5. Verify Live Web Output via `UserData`
Opened the EC2 Public IP in the browser to confirm `"Hello from EC2 UserData!"` was served automatically by `httpd` configured during initial instance launch[cite: 10].

### 6. Explore Stack Updates & Template Studio
Reviewed **Update stack** options (`Create a change set` / `Make a direct update`) and inspected `MyEC2` in **Template Studio** (YAML + Canvas view)[cite: 11, 12].

---

## Key Takeaways & Cleanup

* **Infrastructure as Code:** Templates make infrastructure deployments repeatable, easier to track, and cleaner to manage.
* **UserData Behavior:** `UserData` runs on initial instance launch—updating `UserData` in an existing stack requires understanding update and replacement behavior.
* **Cleanup:** Delete the CloudFormation stack after testing so the EC2 instance terminates and no unnecessary resources remain running.
