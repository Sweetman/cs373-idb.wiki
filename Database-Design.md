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
* **acquitionsCount** _(Integer)_ - The total number of acquisitions, if any. An acquisition is defined as the process of one company obtaining another in pursuit of greater assets/resources.
* **headquarters** _(VARCHAR, 255)_ - The location of the company's headquarters.
* **description** _(VARCHAR, 4000)_ - A brief description of the company.
* **categories** _(VARCHAR, 4000)_ - A list of categories that a company falls under (e.g. Enterprise Software, Governments, SaaS, IaaS, etc)
* **websiteURL** _(VARCHAR, 4000)_ - The URL of the company's main webpage.
* **foundedDate** _(Date)_ - The date in which the company was founded.
* **contactInfo** _(VARCHAR, 255)_ - An email address of how to reach/get in touch with the company.
* **employeesCount** _(Integer)_ - A rough estimation of the total number of employees. Note: We might need to change this from an Integer to a String/VARCHAR, since most of the data given provides a range of the approximate number of employees rather than an exact figure.
* **companyName** _(VARCHAR, 255)_ - The company's name.
* **totalFunding** _(DOUBLE)_ - The total amount of funding or summation of all funds invested by all investors.
* **investorsCount** _(Integer)_ - The total number of investors per a given company.

### Investor
**Description:**

**Attributes:**
* **investorName** _(VARCHAR, 255)_ - The investor's name
* **moneyInvested** _(Integer)_ - The venture capital funds invested in a particular company.
* **investmentCount** _(Integer)_ - The total number of investments made by the investor.
* **headquarters** _(VARCHAR, 255)_ - The location of the investor's headquarters.
* **fundsRaised** _(Double)_ - The total amount of money that the investor's worth and capital used in making investments. Note that this is different than the "moneyInvested" attribute.
* **description** _(VARCHAR, 4000)_ - A brief description of the investor.
* **websiteURL** _(VARCHAR, 4000)_ - The URL of the investor's main webpage.
* **foundedDate** _(Date)_ - The date in which the venture capital firm was founded.
* **type** _(VARCHAR, 4000)_ - The type of the investor (e.g. Venture Capital that does Seed, Early Stage Venture, Later Stage Venture, Private Equity, and Debt Financing Investments)
* **sectors** _(VARCHAR, 4000)_ - The sectors of the investor (e.g. Enterprise Software, Software, Mobile, etc)
* **categories** _(VARCHAR, 4000)_ - A list of categories that a company falls under (e.g. Venture Capital, Finance, etc)

### Member
**Description:**
 
**Attributes:**
* **type** _(VARCHAR, 255)_ - The type of a member within a company. This is indicative of their position/role within in the company (CEO, CFO)
* **memberName** _(VARCHAR, 255)_ - The member's name.
* **gender** _(VARCHAR, 255)_ - The member's gender.
* **personalDetails** _(VARCHAR, 4000)_ - The member's personal description/details.
* **education** _(VARCHAR, 4000)_ - A list of a member's previous education.
* **previousEmployment** _(VARCHAR, 4000)_ - A list of a member's previous employment history.
* **position** _(VARCHAR, 255)_ - The current position help within the company. Note that the type and position are closely related and might overlap in some respects.