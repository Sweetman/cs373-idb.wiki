# Data Models
We've utilized three entities within our data model: Company, Investors, and Members. Note that these entities are subject to change as we transition from phase to phase. We've implemented the following many-to-many relationships between each of these three entities based off of the following, possible conditions:

M:M (companies:investors)
* A company can have multiple investors
* An investor can invest in multiple companies

M:M (companies:members)
* A company can have multiple employees
* An employee can belong to multiple companies

## Oracle Data Model 
![Oracle Data Model](http://res.cloudinary.com/dx4at2j5f/image/upload/v1445128115/oracle_data_model.png)

### Company
**Description:**

**Attributes:** 
* **competitors** _(VARCHAR, 4000)_ - A list of all of a company's competitors. 
* **acquitionsCount** _(Integer)_ - The total number of acquisitions, if any, and is defined as the process of one company obtaining another in pursuit of greater assets/resources.
* **headquarters** _(VARCHAR, 255)_ - The location of the company's headquarters.
* **description** _(VARCHAR, 4000)_ - A brief description of the company.
* **categories** _(VARCHAR, 4000)_ - A list of categories that a company falls under (e.g. Enterprise Software, Governments, SaaS, IaaS, etc)
* **websiteURL** _(VARCHAR, 4000)_ - The URL of the company's main webpage.
* **foundedDate** _(Date)_ - The date in which a company was founded.
* **contactInfo** _(VARCHAR, 255)_ - An email address of how to reach/get in touch with the company.
* **employeesCount** _(Integer)_ - A rough estimation of the total number of employees. Note: We might need to change this from an Integer to a string, since most of the data given provides a range of the approximate number of employees.
* **companyName** _(VARCHAR, 255)_ - The company's name.
* **totalFunding** _(DOUBLE)_ - This is the total amount of funding, a summation of all funds invested by all investors.
* **investorsCount** _(Integer)_ - The total number of investors of a given company.

### Investor
**Description:**

**Attributes:**
* **investorName** _(VARCHAR, 255)_ - 
* **moneyInvested** _(Integer)_ - 
* **investmentCount** _(Integer)_ - 
* **headquarters** _(VARCHAR, 255)_ - 
* **fundsRaised** _(Double)_ - 
* **description** _(VARCHAR, 4000)_ - 
* **websiteURL** _(VARCHAR, 4000)_ - 
* **foundedDate** _(Date)_ - 
* **type** _(VARCHAR, 4000)_ - 
* **sectors** _(VARCHAR, 4000)_ - 

### Member
**Description:**
 
**Attributes:**
* **type** _(VARCHAR, 255)_ - 
* **memberName** _(VARCHAR, 255)_ - 
* **gender** _(VARCHAR, 255)_ - 
* **personalDetails** _(VARCHAR, 4000)_ - 
* **education** _(VARCHAR, 4000)_ - 
* **previousEmployment** _(VARCHAR, 4000)_ - 
* **position** _(VARCHAR, 255)_ - 