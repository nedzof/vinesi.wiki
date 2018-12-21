# Vinesi
## Analysis
### Scenario
Vinesi is an administrative web application. Its purpose is to assist the end user in the administrative management of their real estates. Its functionalities include tenant and property management and lease documentation.

### Use Cases

![](https://github.com/nedzof/vinesi/blob/master/images/Vinesi%20Use%20Case.jpg)

* UC01-[Login to Vinesi] The user can login to the application by entering an e-mail and password. The user should be able 
  to logout once transactions are finished.
* UC02-[Request new password] The user can request a new password to be sent to his email account. 
* UC03-[Show menu] The user can get an overview of tenancy schedules, rent payments, invoices and controlling. 
* UC04-[Edit Objects] The user can edit leases, invoices and expenses. 
* UC05-[Create Objects] The user can create new leases, invoice and expenses. 
* UC06-[Delete Objects] The user can update a lease, invoice or expense file. 
* UC07-[Monitor payments] The user can control the payments done and outstanding. 
* UC08-[Convert list to PDF] The user can convert a lease, invoice or expense list to a PDF file.

## Design
![](https://github.com/nedzof/vinesi/blob/master/images/Layering%20Model.jpg)


![](https://github.com/nedzof/vinesi/blob/master/images/Layering%20Structure.jpg)


## Implementation


In the first part of the implementation of out project we began to program in a procedural structure. But later on realized an object-oriented form would be of more benefit mostly in regard to data access. There we had to restructure our project all over.

We also chose to add some JavaScript code in our program. This can be seen for example in the function "getInvoiceAmountOfMonth". We selected to proceed thus for reasons of simplicity and efficiency.

A functionality we chose to implement is when for example a new lease is to be created that the user can only chose tenants and properties from a drop down list. This means when the form view is called all the tenants and property are called from the database and inserted in to drop down list from where the user can chose from.

Additionally we decide instead of saving the expiration date of invoices and expenses in the database to have a 30 day count down from their start day. This was less information has to entered into the forms.

A further functionality we added is that the monthly invoices for tenant rents are generated with one like. As well as all the expenses are divided equally to all tenants.
