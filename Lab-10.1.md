Change instance type from 

t3.micro  to : 

<img width="231" height="78" alt="image" src="https://github.com/user-attachments/assets/99936ed2-5fbc-4118-8988-b478de150bb2" />


# Part 1– Provision Your AWS Node

## Task 1: Confirm your Learner Lab credentials are active
<img width="937" height="115" alt="image" src="https://github.com/user-attachments/assets/a7a807f8-6bfc-4363-96dc-b19c8fbb0ba3" />


## Task 2: Write a Terraform configuration for one instance
<img width="955" height="431" alt="image" src="https://github.com/user-attachments/assets/1a2f85e9-acb7-46e1-bef2-75a17f38efe5" />

creating the provider.tf 
<img width="690" height="272" alt="image" src="https://github.com/user-attachments/assets/f0c6112a-5993-4330-9221-d1b841152629" />

Creating main.tf
<img width="875" height="939" alt="image" src="https://github.com/user-attachments/assets/0f1a5598-6d44-4fd7-8a4a-890bfb6f06a3" />

<img width="604" height="932" alt="image" src="https://github.com/user-attachments/assets/9ab3274b-e2e4-4987-9724-35d0621d03a0" />

## Task 3: Apply and connect


terraform init 
<img width="907" height="208" alt="image" src="https://github.com/user-attachments/assets/80192ca3-f5f6-43a6-9507-5d18dc3c32db" />

terraform apply 
<img width="937" height="432" alt="image" src="https://github.com/user-attachments/assets/097fcb55-7117-4e12-a528-4534111619a6" />
<img width="923" height="377" alt="image" src="https://github.com/user-attachments/assets/c39f9bf4-ab61-4895-8955-341cc8150981" />

ssh -i k8s-key ubuntu@100.63.205.195
<img width="945" height="348" alt="image" src="https://github.com/user-attachments/assets/95dd7b13-2129-4dd9-98a1-79601a29f034" />

# Part 2- Install Docker and MicroK8s

## Task 4 : Install Docker
<img width="730" height="240" alt="image" src="https://github.com/user-attachments/assets/b30a1e88-1853-455b-915f-70593909de68" />


##Task 5 : Install MicroK8s

<img width="792" height="53" alt="image" src="https://github.com/user-attachments/assets/f434b32e-75e3-4f62-8047-8a582a5d8a9e" />

<img width="928" height="402" alt="image" src="https://github.com/user-attachments/assets/1218ee11-1038-4bd0-86d4-5728f4771e08" />

Creating an alias for `microk8s kubectl` as kubectl

<img width="893" height="83" alt="image" src="https://github.com/user-attachments/assets/0ac20be5-87b3-498d-a8ae-2d6eced9a766" />


# Part 3 _ Deploy a Bare Pod

## Task 6: Write a pod manifest
<img width="920" height="468" alt="image" src="https://github.com/user-attachments/assets/23186b65-ee6e-4a4d-9982-2493415807ee" />


## Task 7: Deploy it 

<img width="838" height="142" alt="image" src="https://github.com/user-attachments/assets/c84f0207-1d3d-47ba-9963-16b20c0bebf3" />

## Task 8: Inspect and log it 
<img width="927" height="333" alt="image" src="https://github.com/user-attachments/assets/e3e25fef-19f9-45a0-9eb4-a1b58baafd15" />

<img width="923" height="352" alt="image" src="https://github.com/user-attachments/assets/d3da2bdf-079e-4272-b86c-7bb8be8c2f44" />


<img width="905" height="245" alt="image" src="https://github.com/user-attachments/assets/4f9cc935-a2da-45b5-bda3-bef5095ce563" />


## Task 9: Remove the pod
<img width="937" height="180" alt="image" src="https://github.com/user-attachments/assets/0efa7b3d-c511-4444-89a8-7aa21a4532cf" />


# Part 4 _ Deploy a Custom Flask App as a Managed Deployment 

## Task 10 : Write the Flask application 

<img width="623" height="78" alt="image" src="https://github.com/user-attachments/assets/50aef70d-1329-42f2-b6d7-26b0686f97c1" />

app.py 
<img width="662" height="367" alt="image" src="https://github.com/user-attachments/assets/103b752d-97fa-46c8-b1f7-0339f96a55e7" />

requirements.txt 
<img width="777" height="107" alt="image" src="https://github.com/user-attachments/assets/74852007-8969-476c-8686-4e0e208d10c5" />



## Task 11: Write the Dockerfile and build the image
creating dockerfile 

<img width="840" height="247" alt="image" src="https://github.com/user-attachments/assets/98f0364f-1ed3-4e41-83a0-2368f5e065a6" />

building dockerfile 

<img width="930" height="165" alt="image" src="https://github.com/user-attachments/assets/de3c5812-c346-4293-a7a3-a076f95feb79" />

verifying 
<img width="902" height="45" alt="image" src="https://github.com/user-attachments/assets/f07be3a2-3531-43f8-a9bb-467a6afbebb3" />


## Task 12:  Give MicroK8s access to your image, via its built-in registry

<img width="932" height="212" alt="image" src="https://github.com/user-attachments/assets/4dfdf2b1-a737-4449-949b-0cebbcf49d29" />

<img width="938" height="445" alt="image" src="https://github.com/user-attachments/assets/5d87b1e8-d619-4917-abb8-34a9a6ef513c" />


## Task 13: Write the Deployment manifest 
<img width="961" height="400" alt="image" src="https://github.com/user-attachments/assets/51fd1750-0dba-49c0-8bb9-35aa0eebae23" />

<img width="938" height="387" alt="image" src="https://github.com/user-attachments/assets/7ebfd784-d91e-4323-a358-1608c7ad3713" />

## Task 14: Write the Service manifest 
service.yml

<img width="935" height="400" alt="image" src="https://github.com/user-attachments/assets/72e97e9b-f9b4-4df0-889c-97443a82b879" />


## Task 15 : Apply both manifests and verify
<img width="852" height="50" alt="image" src="https://github.com/user-attachments/assets/0b99311b-4eb8-4135-99dc-abcdf34dfae2" />

<img width="930" height="272" alt="image" src="https://github.com/user-attachments/assets/0d730df7-4dd7-41c1-8ee8-4d3aaa31acd2" />

## Task 16: Access the app from outside
   used my mobile phone 

<img width="1080" height="2340" alt="shared image" src="https://github.com/user-attachments/assets/b49cc448-1584-49b0-9d55-410f62aa37f7" />

## Task 17: Scale the deployment

<img width="950" height="275" alt="image" src="https://github.com/user-attachments/assets/699fd499-4e10-460d-ba2a-6b6373833728" />

# Part 5- Clean up 

## Task 18: Remove the Kubernetes resources

<img width="935" height="351" alt="image" src="https://github.com/user-attachments/assets/bdbc2eaf-70e8-4aab-a52d-83e92dcc93de" />


## Task 19:  Destroy the AWS node

<img width="922" height="408" alt="image" src="https://github.com/user-attachments/assets/0f554bb8-1a0e-4988-814c-f9af7ed81974" />

<img width="927" height="468" alt="image" src="https://github.com/user-attachments/assets/4de19d8a-b61a-4849-b6b5-c97d98fb6534" />


