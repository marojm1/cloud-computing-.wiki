## Generate a key pair 
<img width="562" height="263" alt="Screenshot 2026-08-27 101909" src="https://github.com/user-attachments/assets/2745b55a-12cb-4cad-8d60-08aa3a97b867" />


## Import key pair
<img width="568" height="339" alt="image" src="https://github.com/user-attachments/assets/7822d205-cc5c-45e9-b765-3a808115a331" />

## Launch  Instance Wizard 

<img width="529" height="717" alt="image" src="https://github.com/user-attachments/assets/3cdbc25e-e127-49b2-ab05-b71492619d0d" />


## associate a floating I p 
<img width="464" height="81" alt="image" src="https://github.com/user-attachments/assets/20d4b1bd-6d93-4738-829a-d142b38a93ea" />


## Connect over SSH
<img width="567" height="362" alt="image" src="https://github.com/user-attachments/assets/432712ac-4ba8-43a2-85c2-e4bae324a704" />

# Part 4 – Create, Attach, and Mount a Volume

## Create a volume 
<img width="752" height="294" alt="image" src="https://github.com/user-attachments/assets/88effede-d4b0-47ff-9a52-b635aa6f14b6" />

## Attach volume 
<img width="475" height="269" alt="image" src="https://github.com/user-attachments/assets/d354a4f6-c195-46bf-87dc-47cba98502b3" />

## Initialise and mount the volume, inside the instance

`lsblk`

<img width="443" height="141" alt="image" src="https://github.com/user-attachments/assets/0d5c2a8b-49b5-4d08-99d8-d371e2454d8f" />

`sudo mkfs.ext4 /dev/vdb`

<img width="467" height="180" alt="image" src="https://github.com/user-attachments/assets/406b27d8-7be8-4698-b619-f8c887513da3" />

<img width="514" height="109" alt="image" src="https://github.com/user-attachments/assets/20fb396d-a53d-4707-aedc-efbb20bbe31f" />

# Part 5 – Setting Up the OpenStack CLI

## Create and activate a Python virtual environment 


## Install the OpenStack client tools
`pip install python-openstackclient python-ceilometerclient python-heatclient python-neutronclient python-swiftclient python-octaviaclient

openstack --version`

<img width="588" height="370" alt="image" src="https://github.com/user-attachments/assets/9648fe92-ca04-4583-9c09-1d2a9bfaa298" />

##  Download and source your credentials (RC file)

<img width="574" height="114" alt="image" src="https://github.com/user-attachments/assets/62b8c272-1acc-449d-9dbc-ea27f7208b5a" />

# Part 6 

## Find a free subnet range 

<img width="573" height="194" alt="image" src="https://github.com/user-attachments/assets/ec7fe2c0-b846-418a-a20b-d1e15a877b52" />

## Create your network, subnet, and router


