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

<img width="931" height="408" alt="image" src="https://github.com/user-attachments/assets/0b21b85c-8edc-4ed4-97f7-f546060abda2" />

## Task 19: Deploy the stack from the manager
From the directory containing docker-compose.yml, deploy the stack:

<img width="947" height="242" alt="image" src="https://github.com/user-attachments/assets/977a7167-93af-44c0-bb7e-07a92e681300" />

Check the deployed services :   

<img width="940" height="241" alt="image" src="https://github.com/user-attachments/assets/1a41d226-cb75-44f9-a604-505842ceb96b" />


You can also check where the services are running: 

<img width="936" height="586" alt="image" src="https://github.com/user-attachments/assets/a069ca0e-67b8-4d73-bfb5-74c3ebf9d831" />

# Part 6– Inspecting Placement
## Task 20: See where each service’s tasks landed

<img width="1105" height="788" alt="image" src="https://github.com/user-attachments/assets/acb63cec-07ec-41ad-977b-6761eee204ce" />

**Observation — Task 22:**

When checking node task distribution, no node was found completely idle. Swarm's default scheduler had already spread the `web` and `redis` tasks across all three nodes with exactly one non-global task per node (manager: `web.1`; worker 1: `web.2`; worker 2: `redis.1`). The `nginx` service was present on all three nodes regardless, since its `deploy: mode: global` setting runs one replica on every node by definition, independent of scheduling decisions for the other services.

This shows that Swarm's default scheduler already performs reasonable load-balancing across available nodes without any explicit configuration — it doesn't leave nodes idle if it can help it. Since the lab's premise (an idle node existing to label) didn't hold in this deployment, I selected one of the two workers (`ip-172-31-46-171`) to label instead, since Task 23's placement constraint would force both `web` replicas onto it regardless of the current task distribution. This highlights the actual purpose of placement constraints and preferences: they're needed to *override* the scheduler's default balancing behaviour when specific placement is required, rather than to create balance that doesn't already exist by default.

## Task 21:  Confirm from the containers themselves
docker service ps tells you which node each task is on; to see the actual containers, SSH
into that specific instance’s public IP and run:

<img width="1512" height="85" alt="image" src="https://github.com/user-attachments/assets/e4268104-96b8-4b30-a94c-3a2d0cb7d229" />


# Part 7– Placement Constraints and Preferences
In Docker Swarm you cannot pin a specific replica to a specific node directly, but you can influence
scheduling with labels.
## Task 22: Label the idle node
At this point only your manager and one worker likely have tasks running on them. Label
your second, idle worker:

- **Observation:** No node was actually idle — Swarm had already spread `web` and `redis` one-per-node on its own — so I labelled a worker anyway, since Task 23's constraint would force both `web` replicas there regardless.

<img width="792" height="50" alt="image" src="https://github.com/user-attachments/assets/e8f95664-ed2d-4eb3-a336-9feef8cf51a4" />

verify: 
<img width="710" height="219" alt="image" src="https://github.com/user-attachments/assets/c854f54d-18e0-4013-9a30-a500b622d5bc" />


## Task 23: Add a placement constraint
In docker-compose.yml
<img width="407" height="658" alt="image" src="https://github.com/user-attachments/assets/f1107fd8-a65c-4003-a4f6-f697f6d0ad24" />

deploy the changes : 

<img width="898" height="105" alt="image" src="https://github.com/user-attachments/assets/a4ca04fe-6c4c-4d72-9481-6d4569153054" />
 
verify changes: 

<img width="937" height="155" alt="image" src="https://github.com/user-attachments/assets/7de2937a-b9cd-4b51-b0b5-a9fd4587336a" />

# Part 8– Access, Verify, and Investigate
## Task 24: Load the app in a browser

Navigate to http://<any-node-public-ip>:8000 — Swarm’s routing mesh means any node
in the cluster will route you to a healthy container, not only the one it happens to be running
on locally
### Web filter blocked browser access to the app:
The lab's Task 24 checkpoint (loading http://<node-ip>:8000 in a browser) was blocked by a Fortinet Intrusion Prevention filter on my network, which flagged the raw IP as "Unrated" and refused to load it; I confirmed the deployment itself was working correctly by running curl http://52.91.111.96:8000 from the EC2 box instead, which returned the full page HTML (request served by a specific container, request counter incrementing), proving the block was a local network restriction rather than an issue with the Swarm stack.

<img width="932" height="820" alt="image" src="https://github.com/user-attachments/assets/4f623bff-a642-42a1-9890-c44e2f95c26e" />

# Part 9– Clean Up
## Task 25: Tear down the stack and leave the swarm

On the manager:
<img width="905" height="210" alt="image" src="https://github.com/user-attachments/assets/90e490ce-b3ae-4a90-b838-59f1db55e610" /> 
 
on worker 1 : 
<img width="412" height="32" alt="image" src="https://github.com/user-attachments/assets/07f8b11b-7e26-43cb-915d-0e4229bf49a8" />

On worker 2: 
<img width="462" height="60" alt="image" src="https://github.com/user-attachments/assets/054ac375-58be-4342-b924-394cf7a2e40a" />

on manager after worker 1 and worker 2: 
<img width="510" height="43" alt="image" src="https://github.com/user-attachments/assets/ab050eb9-4199-4af5-8fa2-766a819cb5b8" />


## Task 26: Destroy every AWS resource

<img width="945" height="376" alt="image" src="https://github.com/user-attachments/assets/a1208283-304c-443b-8575-5cca0b3494ef" />

<img width="751" height="443" alt="image" src="https://github.com/user-attachments/assets/6d769c4e-3032-482b-aaff-e8775348f523" />








