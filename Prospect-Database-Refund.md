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
decoration_priority will decide the priority of the feature.

### Features

1. [ProspectDatabaseTransaction](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseTransaction.php)

This feature set up the prospect database transaction to be refunded in the refund data object. The function **_getTransaction( )_** is used to set the transaction which internally uses **_fetchTransactionDetail( )_** to get the transaction from the repository

2. [CalculateRefundAmount](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/CalculateRefundAmount.php)

This feature sets the payment amount to be refunded in the data object. **_setRefundAmount()_** function is used to set the amount which uses _[ProspectDatabaseRefundAmount]()_ service to get the refundable amount.

3. [AuthorizeNetTransaction](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetTransaction.php)

This feature sets the transaction details from the Authorize.Net for the transaction id to be refunded. **_prepareAuthNetRequestData()_** function is used to prepare the request data array to get the transaction details from the Authorize.Net. **_getTransactionDetails()_** function is used to get the transaction details which uses the **_[AuthnetAim]()_** service class.

4. [AuthorizeNetRefund](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetRefund.php)


5. [RefundPaymentLog](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/RefundPaymentLog.php)


6. [ProspectDatabaseRemoval](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseRemoval.php)

### UML Diagram 
[![uml](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)  ](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)

