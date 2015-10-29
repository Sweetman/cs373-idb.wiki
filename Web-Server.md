# Getting Started

The first step in creating a web application is simply purchasing a website domain. These domains can be purchased from various websites including the following: [Google Domains](https://domains.google.com/about/), [Namecheap](https://www.namecheap.com/), [GoDaddy](https://www.godaddy.com/). We've decide to use Namecheap because of its simplicity and its ease-of-use that requires little configuration.

## Rackspace
Rackspace, in short, has been quite the trouble to work with. Throughout the middle of our development between Phase 1 and Phase 2, our server was wiped clean due to a "mandatory" Rackspace power cycle. ![Rackspace Power Cycle](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445999927/rackspace_power_cycle.png) These cycles appear to be routine with Rackspace, but unfortunately we were given no notice in advance. Once you've created a server, make sure you enable some sort of back-up mechanism supported by the provider (i.e. data-snapshots).

### Nginx/Gunicorn
Setting up Nginx and Gunicorn was relatively painless. The steps we implemented can be found [here](https://realpython.com/blog/python/kickstarting-flask-on-ubuntu-setup-and-deployment/).