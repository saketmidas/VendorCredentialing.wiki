Symplr\Payment\Refund\Features\Vendor\SubscriptionHistoryLog
===============






* Class name: SubscriptionHistoryLog
* Namespace: Symplr\Payment\Refund\Features\Vendor
* Parent class: [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)





Properties
----------


### $em

    protected \Doctrine\ORM\EntityManager $em





* Visibility: **protected**


### $subscriptionFeatureRepository

    private \Vcs\BaseBundle\Entity\SubscriptionFeatureRepository $subscriptionFeatureRepository





* Visibility: **private**


### $tax

    private \Symplr\Tax\TaxCalculator $tax





* Visibility: **private**


### $statesRepository

    private \Vcs\BaseBundle\Entity\StatesRepository $statesRepository





* Visibility: **private**


### $vendorSubscriptionRepository

    private \Vcs\BaseBundle\Entity\VendorSubscriptionRepository $vendorSubscriptionRepository





* Visibility: **private**


### $subscriptionVersionRepository

    private \Vcs\BaseBundle\Entity\SubscriptionVersionRepository $subscriptionVersionRepository





* Visibility: **private**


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



### updateHistory

    mixed Symplr\Payment\Refund\Features\Vendor\SubscriptionHistoryLog::updateHistory(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### getActiveSubscription

    null|object Symplr\Payment\Refund\Features\Vendor\SubscriptionHistoryLog::getActiveSubscription(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### addHistory

    mixed Symplr\Payment\Refund\Features\Vendor\SubscriptionHistoryLog::addHistory(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### addPackagePayment

    mixed Symplr\Payment\Refund\Features\Vendor\SubscriptionHistoryLog::addPackagePayment(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**



### nextFeature

    mixed Symplr\Payment\Refund\RefundFeatureDecorator::nextFeature(\Symplr\Payment\Refund\RefundData $data)





* Visibility: **public**
* This method is defined by [Symplr\Payment\Refund\RefundFeatureDecorator](Symplr-Payment-Refund-RefundFeatureDecorator.md)


#### Arguments
* $data **[Symplr\Payment\Refund\RefundData](Symplr-Payment-Refund-RefundData.md)**


