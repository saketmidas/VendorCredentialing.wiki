Symplr\Payment\Refund\Features\Vendor\RefundPaymentLog
===============

This feature adds the payment success and failure logs in the corresponding database
entities PaymentSuccessLog and PaymentFailureLog
Class RefundPaymentLog




* Class name: RefundPaymentLog
* Namespace: Symplr\Payment\Refund\Features\Vendor
* Parent class: [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)





Properties
----------


### $authNetResponse

    public mixed $authNetResponse





* Visibility: **public**


### $em

    protected \Doctrine\ORM\EntityManager $em





* Visibility: **protected**


### $serializer

    private \JMS\Serializer\SerializerInterface $serializer





* Visibility: **private**


### $area

    private mixed $area





* Visibility: **private**


### $authNetAim

    protected \Symplr\AuthnetAim\AuthnetAim $authNetAim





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



### payFailureLog

    mixed Symplr\Payment\Refund\Features\Vendor\RefundPaymentLog::payFailureLog(\Symplr\Payment\Refund\RefundData $data)

This function logs the payment failure log



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### paySuccessLog

    boolean Symplr\Payment\Refund\Features\Vendor\RefundPaymentLog::paySuccessLog(\Symplr\Payment\Refund\RefundData $data)

Thid function logs the payment success log



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### paymentRefundLog

    boolean Symplr\Payment\Refund\Features\Vendor\RefundPaymentLog::paymentRefundLog(\Symplr\Payment\Refund\RefundData $data)

This function logs the payment refund log in the entity VendorPaymentRefundLog in
case of successful refund



* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### nextFeature

    mixed Symplr\Payment\Refund\RefundFeatureDecorator::nextFeature(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**
* This method is defined by [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**


