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

1. [ProspectDatabaseTransaction](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseTransaction.php)

This feature is used to fetch the prospect database transaction from the database and set the data in the refund data object. 

2. [CalculateRefundAmount](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/CalculateRefundAmount.php)

This feature sets the amount to be refunded in the data object. 
For all refund type we are using this feature, we have the second parameter of the ___construct_ in which we are using [Strategy Pattern]() to pass the Strategy(refund type) object which is implemented to get refund amount. 

```php
public function __construct(RefundFeatureInterface $feature, RefundAmountInterface $refundAmount)
```

In this case we are passing the ProspectDatabaseRefundAmount Strategy in service configuration file [prospect_refund.yml](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Vcs/VcBundle/Resources/config/prospect_refund.yml)

```
vendor.prospect.calculate.amount:
            class: Symplr\Payment\Refund\Features\Vendor\CalculateRefundAmount
            arguments: ["@vendor.prospect.calculate.amount.inner", "@symplr.payment.refund.services.prospect_database_refund_amount"]
```

3. [AuthorizeNetTransaction](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetTransaction.php)

This feature sets the transaction details from the Authorize.Net for the transaction id to be refunded.

 **_prepareAuthNetRequestData()_** function sets the request data array in the format which is required to get the transaction details from the Authorize.Net. 

**_getTransactionDetails()_** function is used to get the transaction details which uses the **_[AuthnetAim]()_** service class.

4. [AuthorizeNetRefund](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetRefund.php)

This feature is used to refund the payment using Authorize.Net refund API. 

**_prepareAuthNetRefundRequestData()_** function is used to set the request data array in the format required by the refund API

**_processRefund()_** function is using the **_[AuthnetAim]()_** service class to refund the payment. 

5. [RefundPaymentLog](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/RefundPaymentLog.php)

This feature adds the payment success and failure logs in the corresponding database entities **_[PaymentSuccessLog]()_** and **_[PaymentFailureLog]()_** 

**_paySuccessLog()_** function logs the success log and **_payFailureLog()_** function logs the payment failure log

**_paymentRefundLog()_** function logs the payment refund log in the entity **_[VendorPaymentRefundLog]()_** in case of successful refund.

6. [ProspectDatabaseRemoval](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseRemoval.php)

This feature removes the Prospect Database subscription from the vendor account and adds the history for the same in the database.

**_remove()_** function is used to delete the Prospect Database subscription and **_addHistory()_** function is used to insert the history in [PaymentHistory]() table.

Both the function depends on the [ProspectDatabase]() service class.

### UML Diagram 
[![uml](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)  ](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)

