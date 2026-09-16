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

fixed main.tf 

## Task 9: Apply

fixed main.tf: 
<img width="961" height="987" alt="image" src="https://github.com/user-attachments/assets/723eb029-f495-4a07-906b-980551a2e7a5" />
<img width="966" height="571" alt="image" src="https://github.com/user-attachments/assets/d1008ed2-11de-4895-8c0e-0bc268d4d7ba" />










