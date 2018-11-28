## Summary

Prospect Database refund section is used to refund the payment of **Prospect Database** subscription using the Authorize.Net refund API. 

## Architecture

### Introduction
We have used [Decorator Design Pattern](https://phpenthusiast.com/blog/the-decorator-design-pattern-in-php-explained) and divided the functionality in features.

### Implementation of decorator container
The configuration file is [prospect_refund.yml](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Vcs/VcBundle/Resources/config/prospect_refund.yml). Here we add all the feature services and their priority. 
Example to implement a new feature we just add this:

```
        vendor.prospect.transaction:
            class: Symplr\Payment\Refund\Features\Vendor\ProspectDatabaseTransaction
            public: false
            decorates: vendor.prospect.refund
            decoration_priority: -1
```
_decoration_priority_ will decide the priority of the feature.

### Features

1. [Prospect Database Transaction](Feature-Prospect-Database-Transaction)
2. [Calculate Refund Amount](Feature-Calculate-Refund-Amount)
3. [Authorize Net Transaction](Feature-Authorize.Net-Transaction)
4. [Authorize Net Refund](Feature-Authorize.Net-Refund)
5. [Refund Payment Log](Feature-Refund-Payment-Log)
6. [Prospect Database Removal](Feature-Prospect-Database-Removal)

### UML Diagram 
[![uml](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)  ](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)

