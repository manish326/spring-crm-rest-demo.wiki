## API Requirements

**Rest Client should be able to-**

* Get a list of customers
* Get a single customer by id
* Add a new customer
* Update a customer
* Delete a customer

## API Details

* POST --> /api/customers --> Create a new Customer
* GET --> /api/customers --> Read a list of customers
* GET --> /api/customers/{customerId} --> Read a single customer
* PUT --> /api/customers --> Update an existing customer
* DELETE --> /api/customers/{customerId} --> Delete an existing customer

## Application Architecture

* CRM Service (Spring Rest) --> Customer Service --> Customer DAO --> DB

## Code Review

* POM.xml file
* All Java Config
* Configuration file for database connection
* Hibernate Entity classes : Customer
* DAO: CustomerDAO
* Service: CustomerService





