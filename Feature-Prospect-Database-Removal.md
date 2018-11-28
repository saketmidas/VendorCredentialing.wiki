Symplr\Payment\Refund\Features\Vendor\ProspectDatabaseRemoval
===============

This feature removes the Prospect Database subscription from the vendor account and
adds the history for the same in the database.

Class ProspectDatabaseRemoval


* Class name: ProspectDatabaseRemoval
* Namespace: Symplr\Payment\Refund\Features\Vendor
* Parent class: [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)





Properties
----------


### $prospectDatabase

    protected \Symplr\ProspectDatabase\ProspectDatabase $prospectDatabase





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



### remove

    boolean Symplr\Payment\Refund\Features\Vendor\ProspectDatabaseRemoval::remove(\Symplr\Payment\Refund\RefundData $data)

This function is used to delete the Prospect Database subscription from the vendor's
account using the ProspectDatabase service class



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### addHistory

    boolean Symplr\Payment\Refund\Features\Vendor\ProspectDatabaseRemoval::addHistory(\Symplr\Payment\Refund\RefundData $data)

This function is used to insert the history in PaymentHistory table using the
ProspectDatabase service class



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### nextFeature

    mixed Symplr\Payment\Refund\RefundFeatureDecorator::nextFeature(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**
* This method is defined by [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**


