# Getting Started

The first step in creating a web application is simply purchasing a website domain. These domains can be purchased from various websites including the following: [Google Domains](https://domains.google.com/about/), [Namecheap](https://www.namecheap.com/), [GoDaddy](https://www.godaddy.com/). We've decide to use Namecheap because of its simplicity and its ease-of-use that requires little configuration.

## Rackspace
![Rackspace Developer+ Program](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446515968/HardCarryWiki/rackspace_developer.png)

**Getting started:**
* Start by signing up/registering with [Rackspace's Developer+ Program](https://developer.rackspace.com/signup/). 
* After you've created an account, head over to the [Rackspace Cloud Control Panel](https://mycloud.rackspace.com/). It's here that you'll be able to start creating your server to host your web application/framework.
* Simply follow the steps


### Problems/Prevention
Rackspace, in short, has been quite the trouble to work with. Throughout the middle of our development between Phase 1 and Phase 2, our server was wiped clean due to a "mandatory" Rackspace power cycle. ![Rackspace Power Cycle](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445999927/rackspace_power_cycle.png) These cycles appear to be routine with Rackspace, but unfortunately we were given no notice in advance. Once you've created a server, make sure you enable some sort of back-up mechanism supported by the provider (i.e. data-snapshots).

### Nginx/Gunicorn
Setting up Nginx and Gunicorn was relatively painless. The steps we implemented can be found [here](https://realpython.com/blog/python/kickstarting-flask-on-ubuntu-setup-and-deployment/). Make sure to follow Parts 1 and 2 line-by-line in order to set up all of the different libraries, frameworks, and your environment correctly on your Rackspace server.

After you've completed setting up your Rackspace server and configuring Nginx/Gunicorn correctly, you can set up your domain name using Namecheap. Simply copy the IP address of your Rackspace server which can be found here:
![Rackspace IP address](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446102993/HardCarryWiki/Rackspace.png). Take this IP address and follow these steps [here](https://www.namecheap.com/support/knowledgebase/article.aspx/1162/46/how-can-i-point-my-domain-name-to-my-home-servers-ip) to allow your IP address to be re-directed to your new domain name.

#PROFIT!