Welcome to the Point-Domain-Name-To-Site wiki!

# Install Nginx and host a website in VM

## Update the System and Install Nginx Service
`sudo apt update`
`sudo apt install nginx -y`
`nginx -v`
`sudo systemctl status nginx`

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/c31e491a-0ffa-40bc-9528-ac9b35da0790)

## Check the Website running on browser using Public IP

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/096481b5-f903-4ba8-a3ae-56dc64e85e53)

## You can also change the index.html file to change the static website content as per your requirements.

## Open the Http (80) and Https (443) ports to the world inside VM Security Group.

![image](https://github.com/himanshumudgal080/Point-Domain-Name-To-Site/assets/114263417/6f31889d-65d0-4e8e-91ed-a8424c0cc910)
