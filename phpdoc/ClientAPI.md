ClientAPI
===============






* Class name: ClientAPI
* Namespace: 





Properties
----------


### $url

    protected mixed $url = NULL





* Visibility: **protected**


### $session_id

    protected mixed $session_id = NULL





* Visibility: **protected**


### $session_hash

    protected mixed $session_hash = NULL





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

    mixed ClientAPI::__construct(null $class, null $url, string $session_id)

ClientAPI constructor.



* Visibility: **public**


#### Arguments
* $class **null**
* $url **null**
* $session_id **string** - UUID



### getSoapClientObject

    \SoapClient ClientAPI::getSoapClientObject()





* Visibility: **public**




### setURL

    boolean ClientAPI::setURL($url)





* Visibility: **public**


#### Arguments
* $url **mixed**



### setSessionID

    boolean ClientAPI::setSessionID($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### setClass

    boolean ClientAPI::setClass($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### calcSessionHash

    string ClientAPI::calcSessionHash($url, string $session_id)

Use the SessionHash to ensure the URL for the session doesn't get changed out from under us without re-logging in.



* Visibility: **public**


#### Arguments
* $url **mixed**
* $session_id **string** - UUID



### getSessionHash

    null ClientAPI::getSessionHash()





* Visibility: **public**




### setSessionHash

    boolean ClientAPI::setSessionHash()





* Visibility: **private**




### isFault

    mixed ClientAPI::isFault($result)





* Visibility: **public**


#### Arguments
* $result **mixed**



### Login

    boolean ClientAPI::Login($user_name, null $password, string $type)





* Visibility: **public**


#### Arguments
* $user_name **mixed**
* $password **null**
* $type **string**



### isLoggedIn

    mixed ClientAPI::isLoggedIn()





* Visibility: **public**




### Logout

    mixed ClientAPI::Logout()





* Visibility: **public**




### __call

    boolean|\ClientAPIReturnHandler ClientAPI::__call($function_name, array $args)





* Visibility: **public**


#### Arguments
* $function_name **mixed**
* $args **array**


