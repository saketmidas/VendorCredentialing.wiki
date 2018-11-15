## Summary

Prospect Database refund section is used to refund the payment of **Prospect Database** subscription using the Authorize.Net refund API. 

## Architecture

### Introduction
We have used [Decorator Design Pattern](https://phpenthusiast.com/blog/the-decorator-design-pattern-in-php-explained) and divided the functionality in features.

### UML Diagram 
[![uml](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)  ](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)
![uml](Images/Payment/Refund/ProspectDatabaseRefund-UML.JPG)  



We have used symfony decorator service to use the decorator classes.



The configuration file for the decorator service is [prospect_refund.yml](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Vcs/VcBundle/Resources/config/prospect_refund.yml)

Following decorators (features) are used in the Prospect Database refund process. 

1. [ProspectDatabaseTransaction.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseTransaction.php)

* This decorator sets the prospect database transaction and payment to be refunded.

2. [CalculateRefundAmount.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/CalculateRefundAmount.php)

* This decorator uses the sf/src/Symplr/Payment/Refund/Services/ProspectDatabaseRefundAmount.php service class to calculate the refundable amount.

3. [AuthorizeNetTransaction.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetTransaction.php)

* This decorator is used to get the transaction details from the Authorize.net using the transaction id which is being refunded.

4. [AuthorizeNetRefund.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/AuthorizeNetRefund.php)

* This decorator uses the Authorize.Net service class to send the refund request to the payment gateway and set the Reponses.

5. [RefundPaymentLog.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/RefundPaymentLog.php)

* This decorator uses log the payment success and failure logs in the corresponding database entities sf/src/Vcs/BaseBundle/Entity/PaymentSuccessLog.php and sf/src/Vcs/BaseBundle/Entity/PaymentFailureLog.php
* Also logs payment refund log in the entity sf/src/Vcs/BaseBundle/Entity/VendorPaymentRefundLog.php in case of successful refund

6. [ProspectDatabaseRemoval.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Symplr/Payment/Refund/Features/Vendor/ProspectDatabaseRemoval.php)

* This decorator removes the Prospect Database subscription from the vendor account and adds the refund history.

The controller action for the process is RefundProspectDatabaseAction in the [RefundController.php](https://github.com/ssuhane/VCS/blob/VC-6337_renewal_refund/sf/src/Vcs/VcBundle/Controller/RefundController.php)
