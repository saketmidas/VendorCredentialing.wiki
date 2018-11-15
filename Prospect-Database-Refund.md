## Summary

Prospect Database refund section is used to refund the payment of **Prospect Database** subscription using the Authorize.Net refund API. 

## Architecture

### Introduction
We have used [Decorator Design Pattern](https://phpenthusiast.com/blog/the-decorator-design-pattern-in-php-explained) and divided the functionality in features.

### UML Diagram 
[![uml](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)  ](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)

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
decoration_priority will decide the priority of the feature.

### Features

1. [ProspectDatabaseTransaction](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseTransaction.php)


2. [CalculateRefundAmount.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/CalculateRefundAmount.php)


3. [AuthorizeNetTransaction.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetTransaction.php)


4. [AuthorizeNetRefund.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetRefund.php)


5. [RefundPaymentLog.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/RefundPaymentLog.php)


6. [ProspectDatabaseRemoval.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseRemoval.php)


