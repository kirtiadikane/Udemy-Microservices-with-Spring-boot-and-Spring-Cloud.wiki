# Welcome to the Udemy-Microservices-with-Spring-boot-and-Spring-Cloud wiki!


**Wiki page created by Kirti**

### Step 06 - Why is Docker Popular

One of the most important things, is you should understand the big picture around why Docker is becoming famous. One of the things we saw, was installing Docker on our local 
machine was very, very easy, so developers can use Docker easily. Now, what's happening these days, is most of our environments are deployed on the cloud. The awesome thing 
about Docker is you can install Docker on cloud also very, very easily. Most of the cloud providers actually provide container based services. So they provide services where 
you just need to tell, "Run this container," and it would automatically run on the cloud.

Before Docker, virtual machines were very, very popular. You have the hardware, you have a host operating system installed on top of the hardware, and we had something called 
the Hypervisor to manage your virtual machines. So each of these was a virtual machine, so you have virtual machine one, virtual machine two, virtual machine three. And each 
virtual machine had a guest OS, and on top of it, you have the software that you'd want to install to run your application, and on top of it is your application. One of the 
major problems with these virtual machine architecture, was typically these are heavy weight. We had two operating systems, host operating system and guest operating system, 
and that makes the whole thing a little heavy. And that's where Docker comes in. If you have some infrastructure and if you have some host operating system installed on top of it, 
all that you need to do is to install the Docker engine for that specific operating system and Docker would take care of managing these containers. The Docker image contains all 
that is needed to run a container. All the libraries, all the software, are directly part of these containers. Because there is just one OS, the host OS, Docker is relatively 
lightweight, and therefore it is very, very efficient. And that's why you would see that all the cloud providers provide a number of services around Docker.
Today, It's very, very easy to deploy something related to Docker onto any of the cloud providers.
Azure provides a service called Azure Container Service. AWS, Amazon Web Services, provides a service called Elastic Container Service. So the thing which we are understanding 
right now, is the fact that using Docker on local is very easy and using Docker on the cloud is also very easy. And that's the reason why Docker is becoming really, really popular 
during the last few years.


