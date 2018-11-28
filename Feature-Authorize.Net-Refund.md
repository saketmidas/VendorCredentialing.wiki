Symplr\Payment\Refund\Features\Vendor\AuthorizeNetRefund
===============

This feature is used to fetch the prospect database transaction from the database and set the data in the refund data object.

Class AuthorizeNetRefund


* Class name: AuthorizeNetRefund
* Namespace: Symplr\Payment\Refund\Features\Vendor
* Parent class: [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)





Properties
----------


### $authNetAim

    protected mixed $authNetAim





* Visibility: **protected**


### $authNetRefundRequestData

    protected mixed $authNetRefundRequestData = array()





* Visibility: **protected**


### $authNetRefundResponseData

    protected mixed $authNetRefundResponseData = array()





* Visibility: **protected**


### $feature

    public \Symplr\Payment\Refund\RefundFeatureInterface $feature





* Visibility: **public**


Methods
-------


### __construct

    mixed Symplr\Payment\Refund\RefundFeatureDecorator::__construct(\Symplr\Payment\Refund\RefundFeatureInterface $feature)

RefundFeatureDecorator constructor.



* Visibility: **public**
* This method is defined by [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)


#### Arguments
* $feature **[Symplr\Payment\Refund\RefundFeatureInterface](Symplr-Payment-Refund-RefundFeatureInterface.md)**



### process

    mixed Symplr\Payment\Refund\RefundFeatureInterface::process(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**
* This method is defined by [Symplr\Payment\Refund\RefundFeatureInterface](Symplr-Payment-Refund-RefundFeatureInterface.md)


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### prepareAuthNetRefundRequestData

    array Symplr\Payment\Refund\Features\Vendor\AuthorizeNetRefund::prepareAuthNetRefundRequestData(\Symplr\Payment\Refund\RefundData $data)

This function is used to set the request data array in the format required
by the refund API



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### processRefund

    boolean Symplr\Payment\Refund\Features\Vendor\AuthorizeNetRefund::processRefund(\Symplr\Payment\Refund\RefundData $data)

This function uses the AuthNetAim service to process the payment refund through
Authorize.Net



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### nextFeature

    mixed Symplr\Payment\Refund\RefundFeatureDecorator::nextFeature(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**
* This method is defined by [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**


