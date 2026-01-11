# AWS VPC Peering — Practical Implementation (Step-by-Step)

## Introduction

In AWS, VPC Peering allows private communication between two Virtual Private Clouds (VPCs) using private IP addresses. This project demonstrates cross-region VPC peering between North Virginia (us-east-1) and Mumbai (ap-south-1), enabling secure communication between application and database servers deployed in different regions.

This setup is commonly used in real-world architectures where:

- Applications and databases are isolated in separate VPCs  
- Databases remain private for security reasons  
- A proxy or bastion host is used to access private resources  

## Project Objective

- Create two VPCs in different AWS regions  
- Deploy EC2 instances in public and private subnets  
- Establish VPC Peering between the VPCs  
- Enable private communication between APP server and DB server  
- Verify connectivity using ICMP (ping)  

## Architecture Overview

![Myimage](./images/Architecture.png)  

### Region 1: North Virginia (us-east-1)

- **VPC-A:** 10.0.0.0/16  
- **Public Subnet:** 10.0.0.0/20 (AZ-1a)  
  - Proxy EC2 Instance  
- **Private Subnet:** 10.0.16.0/20 (AZ-1b)  
  - Application EC2 Instance  

### Region 2: Mumbai (ap-south-1)

- **VPC-B:** 192.168.0.0/16  
- **Private Subnet:** 192.168.0.0/22 (AZ-1a)  
  - Database EC2 Instance  

---

## Step-by-Step Implementation

### Step 1: Create VPC-A (North Virginia)

![Myimage](./images/VPC_A.png)  

1. Create VPC-A with CIDR block: 10.0.0.0/16  
2. Create two subnets:

#### Public_Subnet

- CIDR: 10.0.0.0/20  
- AZ: us-east-1a  
- Enable Auto-assign Public IPv4  

#### Private_Subnet

- CIDR: 10.0.16.0/20  
- AZ: us-east-1b  

![Myimage](./images/VPC_B.png )  

3. Create an Internet Gateway  
4. Attach it to VPC-A  
5. Add route in public route table:

- Destination: 0.0.0.0/0  
- Target: Internet Gateway  

---

### Step 2: Launch EC2 Instances in VPC-A

![Myimage](./images/A_instances.png)  

1. Launch Proxy EC2 instance in the Public Subnet  
2. Launch Application EC2 instance in the Private Subnet  
3. Configure Security Groups:

- Allow SSH (22) from your IP  
- Allow All ICMP-IPv4 (for testing connectivity)  

---

### Step 3: Create VPC-B (Mumbai)

![Myimage](./images/VPC_B.png)  

1. Create VPC-B with CIDR block: 192.168.0.0/16  

![Myimage](./images/B_Subnet.png )  
2. Create Private Subnet:

- CIDR: 192.168.0.0/22  
- AZ: ap-south-1a  

![Myimage](./images/B_instance.png )  

3. Launch Database EC2 instance inside this private subnet  
4. Configure Security Group:

- Allow All ICMP-IPv4  
- Allow SSH only from trusted sources  

---

### Step 4: Connectivity Testing (Before Peering)

1. SSH into the Proxy Server  

```
ssh -i key.pem ec2-user@<public-ip>
```

2. Ping Application Server:

```
ping <APP_Private_IP>
```

- **Result:** Successful  

3. SSH into the Application Server  

4. Ping Proxy Server:

```
ping <Proxy_Private_IP>
```

- **Result:** Successful  

5. Ping Database Server:

```
ping <DB_Private_IP>
```

- **Result:** Failed  

(Because there is no VPC peering connection)


---

### Step 5: Create VPC Peering Connection

1. Go to VPC → Peering Connections (North Virginia Region)  
2. Create peering connection with:

- Requester VPC: VPC-A  
- Accepter VPC ID: VPC-B  
- Accepter Region: Mumbai 
3. Switch to Mumbai Region  
4. Accept the VPC peering request  

- **Result:** Peering connection is now established 

![Myimage](./images/Screenshot%202025-12-24%20190857.png )  


![Myimage](./images/Screenshot%202025-12-24%20190945.png )  

---

### Step 6: Update Route Tables

#### In VPC-A (Private Subnet Route Table)

Add route:

- Destination: 192.168.0.0/16  
- Target: VPC Peering Connection  

![Myimage](./images/A_RT.png )  

#### In VPC-B (Private Subnet Route Table)

Add route:

- Destination: 10.0.0.0/16  
- Target: VPC Peering Connection  

![Myimage](./images/B_RT.png)  

---

### Step 7: Connectivity Testing (After Peering)

1. SSH into Application Server  
2. Ping Database Server:

```
ping <DB_Private_IP>
```

- **Result:** Successful response received  

![Myimage](./images/APP_cmd.png )  

This confirms that VPC peering is working correctly and private communication is established across regions.

---

## Conclusion

In this project, we successfully implemented cross-region VPC peering between North Virginia and Mumbai. By correctly configuring CIDR blocks, route tables, and security groups, we enabled secure private communication between application and database servers deployed in separate VPCs.

This architecture improves:

- Security  
- Scalability  
- Real-world cloud design practices  
