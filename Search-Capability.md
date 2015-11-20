#SQLAlchemy-Searchable
[SQLAlchemy-Searchable](https://sqlalchemy-searchable.readthedocs.org/en/latest/index.html) provides full-text search capabilities and functionality for SQLAlchemy models. However, it should be noted that this tool currently only supports PostgreSQL databases. Since our web application's backend is implemented using both SQLAlchemy and PostgreSQL, this tool was absolutely perfect for what we needed in order to implement a site-wide search.

#Quick Start
###Assumptions
* **Assumption 1:** The focus of this section is to implement a search functionality, so the following instructions will be based on the assumption that you already have PostgreSQL and a database already set up. If not, you can find more instructions/tutorials on how to get started [here](http://www.techrepublic.com/blog/diy-it-guy/diy-a-postgresql-database-server-setup-anyone-can-handle/).
* **Assumption 2:** The second assumption assumes that you're already familiar with SQLAlchemy. While it is relatively simple to pick up, it's important that you understand the basics and the mechanics of how it works. If not, then start familiarizing yourself with the basics [here](http://docs.sqlalchemy.org/en/rel_1_0/orm/tutorial.html). (I confess, the documentation is relatively dense, but it'll be worth it!)

### Getting Started
Now that we have the assumptions out of the way, you can start implementing your search functionality!

Getting started with SQLAlchemy-Searchable was relatively painless and the steps for installation can be found [here](https://sqlalchemy-searchable.readthedocs.org/en/latest/installation.html). Afterwards, you can move onto the **QuickStart** section. I highly recommend going through each of the steps listed and understanding how the dummy table/example works so you can easily integrate these steps with your own web application.

And from there, that's really all there is to it! Simply integrate this functionality with your front-end search bar, and you're set.

###Logical Operations
One of the reasons we've chosen SQLAlchemy-Searchable over some of the other searching frameworks out there (i.e. [Apache Solr](http://lucene.apache.org/solr/), [Apache Lucene](https://lucene.apache.org/core/)) stems strictly from its simplicity and ease of use. It provides a human-readable format for development and provides a relatively simple search query parser using logical operators including AND, OR, Negation, etc.

`query = search(query, 'Aatrox')`

`query2 = search(query, 'Annie and Aatrox')` - using AND

`query3 = search(query, 'Annie or Aatrox')` - using OR

The following three lines/queries accentuate the simplicity of the search functionality and demonstrates its simple, yet powerful capabilities.

###Front-End Integration
SQLAlchemy-Searchable provides the capability of doing the back-end database queries, and assuming that you've created a REST API for your dataset, you can simply use your API to query out data based off the SQLAlchemy-Searchable results. Given that your API returns a JSON, the next step would simply be a matter of parsing the data and storing them in a table format or any other format that best fits your data set. 

#Remarks
As a team, we procrastinated and didn't set up the search functionality until the very end of the development phase simply because we simply couldn't find a framework/tool that integrated well with our backend. As mentioned above, we read up on the documentation and implementation for other tools such as Solr, Lucene and [SwiftType](https://swiftype.com/), the first two being relatively too complicated for what we wanted to do. In cases in which your application doesn't serve dynamic content, we'd highly recommend taking a look at SwiftType, a SaaS (Software as a Service) that data-crawls your entire website and creates a complete index of the site for searching.