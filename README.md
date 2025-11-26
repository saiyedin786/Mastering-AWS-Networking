# Mastering-AWS-Networking
PROBLEM STATEMENT
You will build a networking solution for a fictional FinTech company named PayWave Systems.
PayWave recently expanded its operations and separated its workloads into three functional environments:
1.	VPC-A (Application VPC)
2.	Runs the primary payment-processing application (APIs, microservices).
3.	VPC-B (Analytics VPC)
4.	Used by the data engineering team for batch jobs, fraud analytics, and reporting.
5.	VPC-C (Shared Services VPC)
6.	Contains centralized tools such as logging, authentication, secrets management, and monitoring dashboards.
Business requirements:
•	The Application VPC must communicate with Analytics for sending transaction logs.
•	Analytics VPC must communicate with Shared Services for authentication and reports.
•	The Application VPC must also communicate with Shared Services.
•	The company initially wants to explore VPC Peering to understand direct connectivity between environments.
•	Later, due to expected growth, they need a scalable, centralized architecture using Transit Gateway, since VPC Peering will create too many peering pairs to manage.
•	.
Project solution:
 STEP 1: Create VPC-A (Application VPC)
1.	Go to AWS Console → VPC service.
2.	Click “Create VPC”.
3.	Choose “VPC Only”.
4.	Set Name: VPC-A-Application
5.	CIDR block: 10.0.0.0/16
6.	Leave IPv6 disabled unless required.
7.	Click Create.

   <img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/31c1f2f2-6cd4-46f5-92dd-81ca82b7f96a" />


 
Create two subnets:
•	Public subnet: 10.0.1.0/24
•	Private subnet: 10.0.2.0/24

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/155c6aa5-fbcc-4ec5-8aff-e8215c400be0" />
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/4c341c59-8a1b-429c-8b8b-2531134e98a2" />

STEP 2: Create VPC-B (Analytics VPC)
1.	Create VPC
2.	Name: VPC-B-Analytics
3.	CIDR block: 10.1.0.0/16
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/26d6a699-118e-421a-9810-7934b1a9fc9f" />

4.	Create subnets:
•	Public: 10.1.1.0/24
•	Private: 10.1.2.0/24
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/081a1d46-76f3-42a4-8440-90d54fb347d5" />

STEP 3: Create VPC-C (Shared Services VPC)
1.	Create VPC
2.	Name: VPC-C-SharedServices
3.	CIDR block: 10.2.0.0/16
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/9fcaf27e-d4f7-4ba2-a0bd-a9162829655b" />

4.	Create subnets and enabled auto-assign  ipv4 public addresses
•	Public: 10.2.1.0/24
•	Private: 10.2.2.0/24

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/dbcabc4e-9bf4-451d-8c34-ad97d6ef0b8a" />

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/318a4e7a-8411-489f-b016-02bdd23538f4" />

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/c46cf038-c1d6-4d3d-8846-bd2cfefd7071" />

STEP 4: Create Internet Gateways and attach to each VPC
For each VPC:
1.	Go to Internet Gateways → Create IGW.
2.	Name example: igw-vpc-a, igw-vpc-b, igw-vpc-c.
3.	Attach each IGW to its corresponding VPC.
4.	Update public subnet route tables:
•	Add route: Destination 0.0.0.0/0 → Internet Gateway.
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/da63d0bc-4814-4ba5-8734-05a1576e1b3a" />

STEP 5: Launch EC2 Instances for Testing
Do this in each VPC:
1.	Go to EC2 Console → Launch Instance.
2.	Name:
•	app-test-instance
•	analytics-test-instance
•	shared-test-instance
1.	Choose t2.micro or t3.micro (free-tier eligible).
2.	Select the corresponding VPC and public subnet.
3.	Auto-assign public IP: Enable.
4.	Use Ubuntu AMI.
5.	Create a new security group:
•	Allow SSH (22) from your IP
•	Allow ICMP (ping) from the other VPC CIDR blocks (you will update these later).
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/8bcb709c-5c5e-4cdd-90b8-702e378e7319" />

STEP-6: CONFIGURING ROUTE TABLES
For each VPC:
1.	Go to Route Tables → Create Route Table.
2.	Name:
•	rt-public-vpc-a
•	rt-public-vpc-b
•	rt-public-vpc-c
1.	Select VPC accordingly.
2.	After creation → Subnet Associations → Associate the public subnet.
3.	Click Routes → Edit routes → Add route:
4.	Destination: 0.0.0.0/0
5.	Target: Internet Gateway (will attach in next phase, then return here if needed).
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/84adff52-0921-4fe9-b117-f68ab63949b6" />
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/23aeb5e7-69e5-4530-8638-e7dd9a676004" />

STEP-7 : TESTING INTERNAL CONNECTIVITY
Pinging from app-test-instance in public-subnet to app-test-instance in private subnet in vpc-a if failed as no security groups not configured for icmp packets 
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/4ad6b822-cf8a-4bf5-8f16-6c19c4720c88" />
Pinging from analytics-test-instance in public-subnet to analytics-test-instance in private subnet in vpc-a if failed as no security groups not configured for icmp packets 
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/64827fc0-6002-4a29-9f91-c18efcbb5a9c" />
Pinging from shared-test-instance in public-subnet to shared-test-instance in private subnet in vpc-a if failed as no security groups not configured for icmp packets 
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/aebc8187-9795-4c98-8b8e-e5f320731058" />

After enabling icmp in security group in all public and private subnet groups of all 3 vpc pinging started
As below:
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/028ae9ef-a6a5-4b90-b52e-3d166657e30e" />

Internal testing in vpc-a
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/2a8b1507-390a-4514-967a-8dec9131750d" />
Internal testing in vpc-b
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/103857f9-4c0e-4aa5-bec0-d5449a4e5615" />
Internal testing in vpc-c
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/e8d8ea5d-6ec5-4507-81e7-dea3f45e01dd" />


STEP -8:CREATE THE VPC PEERING CONNECTIONS
1.	pcx-a-b (VPC-A ↔ VPC-B)
2.	pcx-b-c (VPC-B ↔ VPC-C)
Steps to Create VPC Peering
For VPC-A ↔ VPC-B:
1.	Go to AWS Console → VPC → Peering Connections.
2.	Click Create Peering Connection.
3.	Name: pcx-a-b
4.	Requester VPC: VPC-A-Application (10.0.0.0/16)
5.	Accepter VPC: VPC-B-Analytics (10.1.0.0/16)	
6.	Create.
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/8942819f-12e3-40fb-9606-4372542778d8" />

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/d9c15074-49ed-4796-bccf-3a04a3376f6d" />

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/ba207a6e-c0d3-4f73-8f65-977262393488" />

Accept the connection:
1.	Select pcx-a-b
2.	Click Actions → Accept Request.
Repeat the process for VPC-B ↔ VPC-C:
•	Name: pcx-b-c
•	Requester: VPC-B-Analytics
•	Accepter: VPC-C-SharedServices
•	Accept the request from the accepter side.
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/7e2ec224-5ff7-4181-8e2d-83e42d6466ad" />

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/d23d25dc-04ee-4b95-b0ad-8f4661274f53" />

At this point, the peering links exist, but traffic will not yet flow.

You must modify routing tables next.
Modifying public and private subnet routing table as below:
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/26764d73-396c-4d65-92b9-f3a16035140e" />

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/56999e0b-b857-481d-819d-1eaf67843d15" />

Vpc-b
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/808d0cf9-2d5b-4c1a-a7ae-04a702b27917" />
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/dd58feb1-1f3c-491e-b98a-50751b8fc64b" />

Vpc-c
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/06786305-ca58-4e09-aac6-a2210eed61bb" 

  Testing ping between vpc-a and vpc-b
  <img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/074fb712-1f4b-4ab2-bc78-b8abf8b27673" />

  Testing ping between vpc-b and vpc-c
  <img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/8b61578f-9a6b-45a5-9b17-1c587bc9944c" />

  Testing ping between vpc-a and vpc-c and not getting successful ping response which is a limitation of peer connection that is not transitive and hence realised this limitation of peer connection and the solution to this problem is implementing transit gateway

  <img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/fb148f2b-5e96-447f-8ff8-5fa41f41afea" />

  STEP-9: CREATE AN AWS TRANSIT GATEWAY
Steps:
1.	Go to AWS Console → VPC.
2.	Under “Transit Gateways”, choose “Create Transit Gateway”.
3.	Name: PayWave-Transit-Gateway
4.	Description: Central Hub for Application, Analytics, and Shared Services
5.	ASN (keep default unless required)
6.	DNS Support: Enable
7.	Auto-accept shared attachments: Disable (default)
8.	Multicast: Disable
9.	Click Create.
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/6399f59c-22a5-41d5-ba5d-8aeff222eef3" />

CREATE ATTACHMENTS FOR EACH VPC
You must attach every VPC to the Transit Gateway.
Attachment 1: VPC-A
1.	Go to Transit Gateway Attachments → Create attachment.
2.	Name: tgw-attach-vpc-a
3.	Transit Gateway: PayWave-Transit-Gateway
4.	Attachment type: VPC
5.	Select VPC: VPC-A-Application
6.	Select subnets: choose private subnets for maximum realism
7.	Create.

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/4011dda5-50b0-4982-b929-f9848c01bc20" />

Attachment 2: VPC-B
Repeat with:
Name: tgw-attach-vpc-b
VPC: VPC-B-Analytics

Attachment 3: VPC-C
Repeat with:
Name: tgw-attach-vpc-c
VPC: VPC-C-SharedServices

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/fde2b94a-da0d-444c-8dac-98d57e3cb23b" />

UPDATE THE VPC ROUTE TABLES
Each VPC must send traffic for other VPCs to the Transit Gateway instead of to the old peering connections.
You will update private route tables since the EC2 instances are in private networks.
For each VPC:
VPC-A route table
Add routes:
10.1.0.0/16 → Transit Gateway
10.2.0.0/16 → Transit Gateway

<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/dd8ba64a-1de4-431c-a084-e9b8c6768bb5" />
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/1ec1f7ee-b172-492e-bc0e-c70036e35323" />


VPC-B route table
Add routes:
10.0.0.0/16 → Transit Gateway
10.2.0.0/16 → Transit Gateway
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/a29e68e9-97ac-44fb-ae3b-c0c62c0faa86" />
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/c5b2d312-3767-45bd-bda7-23678e38621d" />

VPC-C route table
Add routes:
10.0.0.0/16 → Transit Gateway
10.1.0.0/16 → Transit Gateway
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/8877bbe5-2720-4714-a56b-2c4490947478" />
Important:
Remove or disable old peering routes to avoid confusion.
The TGW now handles all connectivity.
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/b71b71e3-85fd-4c4a-b09b-6af9aadfbeb7" />
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/067b9b0c-86e0-4ad8-b9ba-84132989ec22" />

Testing from vpc-b to vpc-a
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/d71e0c29-61df-45a1-ba0f-e4f34ffb5e33" />

Testing from vpc-b to vpc-c
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/27c9380f-2c25-4e7b-840c-43e498717e04" />

Testing from vpc-c to vpc-a
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/695a20c1-9b76-40f7-bea9-8c6f617db502" />

Testing for vpc-c to vpc-b:
<img width="979" height="552" alt="image" src="https://github.com/user-attachments/assets/bb600576-d44c-4aa2-9634-4da20e7e7efe" />



Successfully completed the project thanks
















































