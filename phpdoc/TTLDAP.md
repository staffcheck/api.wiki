TTLDAP
===============






* Class name: TTLDAP
* Namespace: 





Properties
----------


### $data

    public mixed $data = NULL





* Visibility: **public**


### $password_attribute

    private mixed $password_attribute = 'userPassword'





* Visibility: **private**


Methods
-------


### __construct

    mixed TTLDAP::__construct()

TTLDAP constructor.



* Visibility: **public**




### getHost

    boolean TTLDAP::getHost()





* Visibility: **public**




### setHost

    boolean TTLDAP::setHost($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getPort

    integer TTLDAP::getPort()





* Visibility: **public**




### setPort

    boolean TTLDAP::setPort($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBindUserName

    boolean TTLDAP::getBindUserName()





* Visibility: **public**




### setBindUserName

    boolean TTLDAP::setBindUserName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBindPassword

    boolean TTLDAP::getBindPassword()





* Visibility: **public**




### setBindPassword

    boolean TTLDAP::setBindPassword($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBaseDN

    boolean TTLDAP::getBaseDN()





* Visibility: **public**




### setBaseDN

    boolean TTLDAP::setBaseDN($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBindAttribute

    boolean TTLDAP::getBindAttribute()





* Visibility: **public**




### setBindAttribute

    boolean TTLDAP::setBindAttribute($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getUserFilter

    boolean TTLDAP::getUserFilter()





* Visibility: **public**




### setUserFilter

    boolean TTLDAP::setUserFilter($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getLoginAttribute

    boolean TTLDAP::getLoginAttribute()





* Visibility: **public**




### setLoginAttribute

    boolean TTLDAP::setLoginAttribute($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getUserNameSuffix

    boolean TTLDAP::getUserNameSuffix()





* Visibility: **public**




### setUserNameSuffix

    boolean TTLDAP::setUserNameSuffix($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### checkLDAPExtension

    boolean TTLDAP::checkLDAPExtension()





* Visibility: **public**




### isBindAuthentication

    boolean TTLDAP::isBindAuthentication()





* Visibility: **public**




### getFilterQuery

    string TTLDAP::getFilterQuery($user_name)





* Visibility: **public**


#### Arguments
* $user_name **mixed**



### getBindDN

    string TTLDAP::getBindDN($user_name)





* Visibility: **public**


#### Arguments
* $user_name **mixed**



### authenticate

    boolean TTLDAP::authenticate($user_name, $password)





* Visibility: **public**


#### Arguments
* $user_name **mixed**
* $password **mixed**


