login to aws instance using public ip address and key pair 

<img width="559" height="38" alt="image" src="https://github.com/user-attachments/assets/b122f773-be90-48ea-b411-1c1eb3b963b3" />

# Part 1– Set Up Your AWS and Terraform Environment

## Task 1: Prepare your AWS environment

- Do Lab 4.2 aws cli configuration
- confirm the CLI:
 
<img width="765" height="85" alt="image" src="https://github.com/user-attachments/assets/df2f1953-29d7-417e-a31f-7ed3a9be697e" />

## Task 2: Prepare Terraform

- Install Terrafom Lab 7.1 
verfiy installation of Terraform

<img width="743" height="88" alt="image" src="https://github.com/user-attachments/assets/d37cc49c-cfa9-4ae4-9d2a-c423e3d42d2e" />

# Part 2– Provision a Three-Node Cluster with Terraform

## Task 3: Create your Terraform project
<img width="572" height="27" alt="image" src="https://github.com/user-attachments/assets/1ac349a4-e8ab-43f3-a5bd-f67e3932ac8c" />

## Task 4: Generate and register an SSH key pair
<img width="818" height="279" alt="image" src="https://github.com/user-attachments/assets/cab02e69-7504-49c2-b32e-7f57c73151fb" />

## Task 5:  Configure the AWS provider

create provider.tf

<img width="656" height="267" alt="image" src="https://github.com/user-attachments/assets/60d14896-adf5-4297-be09-7fdf96e7ce5c" />


## Task 6:  Look up a current Ubuntu AMI and your default network, instead of
hardcoding ID

Create main.tf and start with two data sources:

<img width="745" height="333" alt="image" src="https://github.com/user-attachments/assets/b27c2598-bd80-43c3-a1ca-36b7accf6d20" />


## Task 7: Import your key pair and create a security group
 appending to main.tf 

<img width="689" height="977" alt="image" src="https://github.com/user-attachments/assets/f1c807cf-47e7-4551-8b6d-9c3401d8bc3b" />

## Task 8: Define the three instances

Append:

<img width="921" height="980" alt="image" src="https://github.com/user-attachments/assets/e87aa81b-0de0-4ac8-b95d-e428a76420ce" />


## Task 9: Apply

fixed main.tf: 

<img width="961" height="987" alt="image" src="https://github.com/user-attachments/assets/723eb029-f495-4a07-906b-980551a2e7a5" />
<img width="966" height="571" alt="image" src="https://github.com/user-attachments/assets/d1008ed2-11de-4895-8c0e-0bc268d4d7ba" />


**terraform init**

<img width="941" height="343" alt="int" src="https://github.com/user-attachments/assets/cf5c270b-aefc-44b3-96e1-fbb46e09a722" />

terraform plan
<img width="1079" height="1866" alt="Screenshot 2026-09-17 151837" src="https://github.com/user-attachments/assets/f9d9a0a1-b388-4c2f-82fe-30f02e5280f9" />

terraform plan -out=tfplan ## save the plan so it can be applied 
<img width="862" height="1662" alt="image" src="https://github.com/user-attachments/assets/fdbbb85a-0d8a-4742-9289-498e2bfacb61" />

 terraform apply tfplan
<img width="578" height="230" alt="image" src="https://github.com/user-attachments/assets/1700187d-64d0-4ada-8d95-7ae4d73d4dc6" />


# Part 3– Install Docker on Every Node

##Task 10: Install Docker on the manager, then each worker

login into the vms
ssh-i swarm-key ubuntu@<instance-public-ip>

manager: 

<img width="846" height="217" alt="image" src="https://github.com/user-attachments/assets/4b9562ec-6940-4d06-8b2f-1b384b9f6f2f" />

worker 1: 

<img width="779" height="181" alt="image" src="https://github.com/user-attachments/assets/63279df2-8f62-4e66-a69e-07d4b3f3caec" />

Worker2 : 

<img width="917" height="184" alt="image" src="https://github.com/user-attachments/assets/6738d641-a752-4230-9d45-b7d70a6e0ee1" />


# Part 4– Initialise the Swarm
## Task 11: On the manager: initialise
 inside the manager vm 

<img width="1070" height="224" alt="image" src="https://github.com/user-attachments/assets/8ce28f46-f20c-4323-bf3d-523f49efc53e" />


##  On each worker: join

worker 1 : 

<img width="1076" height="103" alt="image" src="https://github.com/user-attachments/assets/a52e8da0-193c-47b7-8704-23092b941c9a" />

worker 2 : 

<img width="1077" height="86" alt="image" src="https://github.com/user-attachments/assets/3bfc6f81-5f88-48c4-aea0-33e24777035d" />


## Task 13: On the manager: verify

obtain swarm-token 

<img width="1022" height="125" alt="image" src="https://github.com/user-attachments/assets/0c702e82-0588-491d-9116-acb3a45c4b71" />

#List the nodes in the cluster

<img width="1048" height="204" alt="image" src="https://github.com/user-attachments/assets/809d8003-bacb-41d7-9228-91dcd457f139" />

 Three nodes, one manager (marked Leader) and two workers, all Ready/Active.

# Part 5– Secrets and the Stack File

## Task 14: Create the secret
on the manager: 

<img width="1043" height="132" alt="image" src="https://github.com/user-attachments/assets/3557fed6-f8c3-4fbf-920c-7098f2f447f9" />

## Task 15: Write the stack file 
docker username : 
<img width="769" height="49" alt="image" src="https://github.com/user-attachments/assets/94814735-d781-48f2-92eb-5223a145010b" />

docker-compose.yml
<img width="798" height="878" alt="image" src="https://github.com/user-attachments/assets/2a21aa82-e8d8-4992-9d07-515690c52f6d" />

## Task 16: Copy the application to the manager

Copy the complete lab9 application directory to the Swarm manager. The directory should
contain the application files, deployments/, and docker-compose.yml
On the manager, verify the files:

<img width="657" height="178" alt="image" src="https://github.com/user-attachments/assets/06b7ad5e-6b4f-435f-a3c0-3b76efaa5f96" />

## Task 17: Build the application images on the manager

Build both images from the lab9 directory
<img width="1064" height="250" alt="image" src="https://github.com/user-attachments/assets/b53808f6-5208-4f9d-bb93-ff6bc9f9fc98" />


