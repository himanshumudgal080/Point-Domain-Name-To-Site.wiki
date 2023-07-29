# Lab 5: Create Application Load Balancer & Target Group

## First Create the Target group for the webserver that will listen for 80 Port
 
![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/f4473c75-26ae-4c33-8b38-7d717082f458)

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/a7fd6b5a-a50a-4e60-80ef-7157a2e4d2e1)

## After selecting the instance choose the Port number where the service is running, select the instances from the list and click at "Include as Pending Below"

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/95d7c417-ee11-40dd-b450-13c4a2ca874a)

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/1b64f33a-eb14-480a-a968-fbd0646fd247)

## Once done click at create the Target Group

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/13ecb259-976f-4733-8a6f-f2920ecac4f8)


## Now create the Application Load Balancer for Http & Https Traffic

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/01d19876-ded9-4123-a9d6-38bb76f5640f)


## Choose for "Internet-Facing" under Scheme and select all the subnets after selecting the correct VPC

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/d046946a-9749-4e15-80c3-2ed6c6bf9b43)


## Select the Security Group with Port 80 & 443 open to all and then select the Target Group for Http port 80

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/3ae812c2-cee5-4a62-a70f-961126729d4a)


## Once done, create the Load Balancer

## Check the connectivity by looking at the Target servers Health Check and by hitting the Load Balancer DNS in browser

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/5523f273-1ac9-4bdd-b6de-84c92132ffdb)

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/f53a3adc-311b-4cf9-8fa3-e4635c1fa3f2)

## Once the DNS is working for Http (80) listener, we can update the listener and add the Https (443) rule too.

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/3660f4ef-dabd-43c3-a6b8-04b2f8d18153)

## Select the issued SSL Certificate for the Https configuration

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/5f141460-fabe-4b81-a597-a1227da1e385)

