# Getting Started

## Step 1 - Namecheap
The first step in creating a web application is simply purchasing a website domain. These domains can be purchased from various websites including the following: [Google Domains](https://domains.google.com/about/), [Namecheap](https://www.namecheap.com/), [GoDaddy](https://www.godaddy.com/). We've decide to use Namecheap because of its simplicity and its ease-of-use that requires little configuration. 

**Important:** This is by far the most significant part of creating your web application and it'll stick with you for a while. Make sure you really think about what you pick/use.

## Step 2 - Rackspace
![Rackspace Developer+ Program](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446515968/HardCarryWiki/rackspace_developer.png)

* Start by signing up/registering with [Rackspace's Developer+ Program](https://developer.rackspace.com/signup/). 
* After you've created an account, head over to the [Rackspace Cloud Control Panel](https://mycloud.rackspace.com/). Here you'll be able to start creating your server to host your web application/framework.
* In order to start your own server, follow these steps mentioned [here](http://everett-toews.github.io/rackspace-developer-doubleplusgood/presentation/#/server), starting from the slide titled "Start a Server" to "Secure your server." Note that you DO NOT need to get a public key (this is more work than necessary).
* Once you hit the "Create" button, your server is set up and now you can start by ssh-ing into your server's IP.

## Step 3 - Nginx/Gunicorn
Setting up Nginx and Gunicorn was relatively painless for the most part. The steps we implemented can be found [here](https://realpython.com/blog/python/kickstarting-flask-on-ubuntu-setup-and-deployment/). Make sure to follow Parts 1 and 2 line-by-line in order to set up all of the different libraries, frameworks, and your environment correctly on your Rackspace server. Once you've set this up correctly and have run the following command: 
`gunicorn app:app -b localhost:8000`, you'll be able to see your web application running on your `localhost:8000` port. At this point, you can be certain that you've set up Nginx and Gunicorn correctly.

Now you can go ahead and clone your repo into your Rackspace server and configure the file paths according to your file-directory structure. Follow the steps once again from the top and code in your file paths.

## Step 4 - Configure Namecheap
After you've completed setting up your Rackspace server and configuring Nginx/Gunicorn correctly, you can set up your domain name using Namecheap. Simply copy the IP address of your Rackspace server which can be found here:
![Rackspace IP address](http://res.cloudinary.com/dx4at2j5f/image/upload/v1446102993/HardCarryWiki/Rackspace.png)
(**Note:** The IP address in the figure above has been cropped for security purposes)

Take this IP address and follow these steps [here](https://www.namecheap.com/support/knowledgebase/article.aspx/1162/46/how-can-i-point-my-domain-name-to-my-home-servers-ip) to allow your IP address to be re-directed to your new domain name.

## Step 5 - Profit!

# Problems/Prevention
Rackspace, in short, has been quite the trouble to work with. Throughout the middle of our development between Phase 1 and Phase 2, our server was wiped clean due to a "mandatory" Rackspace power cycle as shown below. ![Rackspace Power Cycle](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445999927/rackspace_power_cycle.png) These cycles appear to be routine with Rackspace, but unfortunately we were given no notice in advance. Once you've created a server, make sure you enable some sort of back-up mechanism supported by the provider (i.e. data-snapshots). 

It should be noted that there are plenty of other server-hosting providers including [Heroku](https://www.heroku.com/) or [Digital Ocean](https://www.digitalocean.com/) which we feel are both better alternatives to setting up a Rackspace server in regards to time/effort.