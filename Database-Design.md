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
* **competitors** _(VARCHAR, 4000)_ - 
* **acquitionsCount** _(Integer)_ - 
* **headquarters** _(VARCHAR, 255)_ - 
* **description** _(VARCHAR, 4000)_ - 
* **categories** _(VARCHAR, 4000)_ - 
* **websiteURL** _(VARCHAR, 4000)_ - 
* **foundedDate** _(Date)_ - 
* **contactInfo** _(VARCHAR, 255)_ - 
* **employeesCount** _(Integer)_ - 
* **companyName** _(VARCHAR, 255)_ - 
* **totalFunding** _(DOUBLE)_ - 
* **investorsCount** _(Integer)_ - 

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