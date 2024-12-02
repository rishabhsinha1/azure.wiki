*Turning a Virtual Machine into a Web Server

** Connecting to our VM through RDP

We have to go into the VM created  Connect

![image](https://github.com/user-attachments/assets/531a8d11-906e-4f6b-a562-3dbbfa452c51)

Select the RDP and download RDP File

![image](https://github.com/user-attachments/assets/a54dd05d-a98e-4b17-8015-cf8d45c73d4f)

Double click on the downloaded RDP File to connect to our VM using RDP Protocol.

Click on Connect

![image](https://github.com/user-attachments/assets/628fa195-1c17-43ca-afdc-3883cc189baa)

Now it will ask for the credentials, here we have to enter the credentials of the administrator account which we created while configuring the VM.

Click on More Choices  Use a different account  Enter Username & Password of Adminnistrator

![image](https://github.com/user-attachments/assets/0b7b7203-239c-433a-9263-4ff59732ebd5)

Click on Yes

![image](https://github.com/user-attachments/assets/b6620671-b941-421e-9090-face89ccb97d)

Now we are connected to our VM through RDP.

![image](https://github.com/user-attachments/assets/20120d8a-614f-4f05-8bca-636d7e48f917)

** Turning the server into a web server

Now for turning this server into a web server , we have to click on Add roles and features

![image](https://github.com/user-attachments/assets/4a8ac781-8ca2-4132-bdd8-97094f683f76)

After that this box will open, Click on Next

![image](https://github.com/user-attachments/assets/7c96c2f0-8267-4bcc-bd74-d1ce189dd487)

We have to go to the Server Roles tab and select Web Server(IIS)

![image](https://github.com/user-attachments/assets/8457c8ae-15e4-4eec-a646-34a601b89d24)

Click on Add Features

![image](https://github.com/user-attachments/assets/89ce7646-c807-42d1-9fb0-f51dafe65a3e)

After that click on next till confirmation page and click on Install

![image](https://github.com/user-attachments/assets/98789903-a033-4836-b514-786e4e34a8a8)

Close this box once the installation is succeeded.

Now we have to go into Internet Explorer and search for Localhost

![image](https://github.com/user-attachments/assets/ab80d8d6-4a8a-4094-9345-3e8020f6d43d)

So our server is now a web server.

** Adding Inbound rules in VM.

For Completeness of this, We have to open Port 80 and Port 443 also , for that we have to add Inbound rules in our VM, Go to VM  Network Settings Create Port Rule  Inbound port rule

![image](https://github.com/user-attachments/assets/816ab08e-da32-4061-8f11-dff1c1b5e13f)

Now we have add HTTP(80) port  Click on Add

![image](https://github.com/user-attachments/assets/1312a4de-cfc4-4506-82e3-da186daa081f)

Same we have to for HTTPS(443) port

![image](https://github.com/user-attachments/assets/ba832dc4-c3ee-486c-8151-1d9a7139ddcc)

Now we can see both the ports are added

![image](https://github.com/user-attachments/assets/8cc06373-0a57-4388-8629-2b132449317a)

Now we have to check if we can access our server using IP.

Go to VM Overview  Copy the public IP

When we paste the IP address in the Internet Explorer, we get the same IIS page.

![image](https://github.com/user-attachments/assets/896ad273-0b56-4967-b238-e697edbcdde8)

So this means we have successfully connected to the web browser by Installing IIS on the machine and opening up the port using networking tab.

Adding a DNS Label	

We can also add a DNS label if required(optional), for that we have to go to the VM we created,

![image](https://github.com/user-attachments/assets/512f3f8b-f6ce-4038-b19e-cb0836254092)

Click on the public IP of the VM and give a DNS Label which same URL we can use to connect to this server and Click on Save.

![image](https://github.com/user-attachments/assets/cbd24b36-e382-4dc8-b798-4ee1df71edb4)

After that we can see the DNS name will show in the VM details,

![image](https://github.com/user-attachments/assets/66385162-cf11-4c2b-9906-89d182914555)

We can copy the same DNS name and use it connect to the server instead of IP,

![image](https://github.com/user-attachments/assets/6b4f283a-7cd3-4fcb-a477-1d97e28b022e)














