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













































Clean up 

Change instance type back to t3.micro 