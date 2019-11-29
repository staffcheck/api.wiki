PaymentServicesClientAPI
===============






* Class name: PaymentServicesClientAPI
* Namespace: 





Properties
----------


### $url

    protected mixed $url = APPLICATION_URL . '/paymentservices'





* Visibility: **protected**


### $user_name

    protected mixed $user_name = NULL





* Visibility: **protected**


### $password

    protected mixed $password = NULL





* Visibility: **protected**


### $cookies

    protected mixed $cookies = array()





* Visibility: **protected**


### $class_factory

    protected mixed $class_factory = NULL





* Visibility: **protected**


### $namespace

    protected mixed $namespace = 'urn:api'





* Visibility: **protected**


### $protocol_version

    protected mixed $protocol_version = 1





* Visibility: **protected**


### $soap_obj

    protected mixed $soap_obj = NULL





* Visibility: **protected**


Methods
-------


### __construct

    mixed PaymentServicesClientAPI::__construct(null $class, $user_name, $password, null $url, $cookies)

PaymentServicesClientAPI constructor.



* Visibility: **public**


#### Arguments
* $class **null**
* $user_name **mixed**
* $password **mixed**
* $url **null**
* $cookies **mixed**



### getSoapClientObject

    \SoapClient PaymentServicesClientAPI::getSoapClientObject()





* Visibility: **public**




### setUserName

    boolean PaymentServicesClientAPI::setUserName($user_name)





* Visibility: **public**


#### Arguments
* $user_name **mixed**



### setPassword

    boolean PaymentServicesClientAPI::setPassword($password)





* Visibility: **public**


#### Arguments
* $password **mixed**



### setCookies

    boolean PaymentServicesClientAPI::setCookies($cookies)





* Visibility: **public**


#### Arguments
* $cookies **mixed**



### setURL

    boolean PaymentServicesClientAPI::setURL($url)





* Visibility: **public**


#### Arguments
* $url **mixed**



### setClass

    boolean PaymentServicesClientAPI::setClass($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### isFault

    mixed PaymentServicesClientAPI::isFault($result)





* Visibility: **public**


#### Arguments
* $result **mixed**



### __call

    boolean|\PaymentServicesClientAPIReturnHandler PaymentServicesClientAPI::__call($function_name, array $args)





* Visibility: **public**


#### Arguments
* $function_name **mixed**
* $args **array**


