Symplr\Payment\Refund\Features\Vendor\AuthorizeNetTransaction
===============

This feature sets the transaction details from the Authorize.Net for the transaction
id to be refunded.

Class AuthorizeNetTransaction


* Class name: AuthorizeNetTransaction
* Namespace: Symplr\Payment\Refund\Features\Vendor
* Parent class: [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)





Properties
----------


### $authNetRequestData

    protected mixed $authNetRequestData = array()





* Visibility: **protected**


### $authNetAim

    protected mixed $authNetAim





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



### prepareAuthNetRequestData

    array Symplr\Payment\Refund\Features\Vendor\AuthorizeNetTransaction::prepareAuthNetRequestData(\Symplr\Payment\Refund\RefundData $data)

This function sets the request data array in the format which is required to get
the transaction details from the Authorize.Net.



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### getTransactionDetails

    boolean Symplr\Payment\Refund\Features\Vendor\AuthorizeNetTransaction::getTransactionDetails(\Symplr\Payment\Refund\RefundData $data)

This function is used to get the transaction details which uses
the AuthnetAim service class.



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### isTransactionNotFound

    boolean Symplr\Payment\Refund\Features\Vendor\AuthorizeNetTransaction::isTransactionNotFound($authNetTransaction)





* Visibility: **public**


#### Arguments
* $authNetTransaction **mixed**



### nextFeature

    mixed Symplr\Payment\Refund\RefundFeatureDecorator::nextFeature(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**
* This method is defined by [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**


