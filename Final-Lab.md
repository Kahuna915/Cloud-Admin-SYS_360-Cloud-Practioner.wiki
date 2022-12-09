## Creating the Network
Create VPC:

![image](https://user-images.githubusercontent.com/62860262/206268133-8424e2f6-c7ed-4295-ad3a-e1ff8ea5aa4a.png)
![image](https://user-images.githubusercontent.com/62860262/206268170-02f0685a-d6f3-4f0e-949e-676049fdb58b.png)


Click Create Subnet:
    
    - Create the public subnet:
![image](https://user-images.githubusercontent.com/62860262/206268226-215ce723-1a28-4f5c-8e90-df910343ed7d.png)

    - Create Private subnet:
![image](https://user-images.githubusercontent.com/62860262/206268307-0313ed97-bd31-4a12-9e5e-28609387551e.png)


Creating internet gateways:
![image](https://user-images.githubusercontent.com/62860262/206268601-04c6f75e-4646-486c-84c8-971fd5ce424c.png)


Actions attach to VPC:

![image](https://user-images.githubusercontent.com/62860262/206268643-e39002b1-aba1-455f-b1d6-ac25cc5169b2.png)

Choose the VPC I created:

![image](https://user-images.githubusercontent.com/62860262/206268687-0b862fbc-c51e-4100-9566-f0d091951f12.png)
    - Which thankfully I took a note of because I forgot to choose the correct VPC



Now create route table:
![image](https://user-images.githubusercontent.com/62860262/206268795-c29e7290-d0c0-4aa9-a58b-7eaeb1104393.png)

Public:

![image](https://user-images.githubusercontent.com/62860262/206268871-da4c3267-fb6e-413b-b777-9521cb62fc11.png)


Repeat the steps for private:
![image](https://user-images.githubusercontent.com/62860262/206268917-8f67892d-16d5-4496-b4d3-de28bd2a51aa.png)


Set the correct associations:
![image](https://user-images.githubusercontent.com/62860262/206268978-0766b0bf-2015-47e8-9f60-33b452c46b8b.png)


Specify on the public route table the internet gateway route:
![image](https://user-images.githubusercontent.com/62860262/206269021-7a1abac4-eed4-418d-94f5-a0ae73134b36.png)


Create an elastic IP:
![image](https://user-images.githubusercontent.com/62860262/206269051-c968573c-b5cb-4bcc-ad92-778d2fa23ca2.png)

Create a NAT Gateway:
![image](https://user-images.githubusercontent.com/62860262/206269081-4a93ab0c-e279-4d08-9afb-48e3a0aba1d6.png)


Launch an instance:

    - Create a key pair: 
![image](https://user-images.githubusercontent.com/62860262/206269143-5bc0d44e-d799-430f-ac11-a5b94356e0e1.png)


Change the network settings to align with our vpc:

![image](https://user-images.githubusercontent.com/62860262/206269192-fdf99e14-8f67-4913-8abc-c6366d97977a.png)
![image](https://user-images.githubusercontent.com/62860262/206269210-10d6ec31-bb61-4321-9aa0-a282ead1b29d.png)
And launch!

Set up a LAMP stack on the instance:
https://tecadmin.net/install-apache24-php7-on-amazon-linux/ 

![image](https://user-images.githubusercontent.com/62860262/206269255-d81237b1-8281-45c3-b2e4-d71b2ce15913.png)
![image](https://user-images.githubusercontent.com/62860262/206269282-d9691b75-7ccc-438f-9773-5c3e378b29ed.png)
![image](https://user-images.githubusercontent.com/62860262/206269304-4c761103-3088-4f59-961a-68f4164d36c0.png)
![image](https://user-images.githubusercontent.com/62860262/206269343-9fb393b4-6e32-40c4-81c7-0d0d16d544a5.png)
![image](https://user-images.githubusercontent.com/62860262/206269414-f47bc237-e8b9-484f-a015-c5797769526d.png)







Creating the jumpbox:
![image](https://user-images.githubusercontent.com/62860262/206269476-2e76b0c0-d7b3-4db2-9a2e-bfe88bcf9af9.png)


Setup jumpbox security group that allows you to ssh to it:
![image](https://user-images.githubusercontent.com/62860262/206269516-78ddb440-ae38-430e-b6c9-9efd0d9aa817.png)


Creating a mariadb server:
https://awswithatiq.com/install-mysql-server-in-amazon-linux-2/

![image](https://user-images.githubusercontent.com/62860262/206269567-873bc4b3-0b80-4b6b-8145-41e95f0fc2bc.png)
![image](https://user-images.githubusercontent.com/62860262/206269590-e071c4f4-36be-42f7-8472-ece7b4821cd4.png)


Setting up monitoring:

![image](https://user-images.githubusercontent.com/62860262/206768504-23c30032-96ca-4100-83aa-2653e73d3b2e.png)


Here the CPU utilization comes up:

![image](https://user-images.githubusercontent.com/62860262/206768528-d8a32bb1-8a85-436f-877c-e7bb0fa0fcd9.png)


Create a CloudWatch alarm:

![image](https://user-images.githubusercontent.com/62860262/206768557-d18bc086-a807-4429-85d9-8bd674349705.png)

Similar to below:

![image](https://user-images.githubusercontent.com/62860262/206768609-a80a857f-7c9c-4918-8776-6e5647b5fff3.png)


Here are the recent alarm dashboard:

![image](https://user-images.githubusercontent.com/62860262/206768631-8cf417aa-dcb0-4954-a533-423dc7bf7e3c.png)


Alarm Configurations:

![image](https://user-images.githubusercontent.com/62860262/206768644-e690007c-d5a4-45e7-a69f-ec85f865fcf8.png)


Cloudtrail S3 Bucket log:

![image](https://user-images.githubusercontent.com/62860262/206768667-cb6c986b-e887-474f-9dc7-ffc3fa6c78c8.png)


These logs show the account ID of the user and any account information associated with the user.
