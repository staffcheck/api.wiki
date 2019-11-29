TimeClock_ACTAtek
===============






* Class name: TimeClock_ACTAtek
* Namespace: 
* Parent class: [TimeClock_Base](TimeClock_Base)





Properties
----------


### $soap_obj

    public mixed $soap_obj = NULL





* Visibility: **public**


### $wsdl

    public mixed $wsdl = 'ACTAtek.wsdl'





* Visibility: **public**


### $firmware_file

    public mixed $firmware_file = 'ACTAtek.firmware'





* Visibility: **public**


### $session_id

    public mixed $session_id = NULL





* Visibility: **public**


### $data

    public mixed $data = array()





* Visibility: **public**


### $failed_connection

    public mixed $failed_connection = FALSE





* Visibility: **public**


### $connection_timeout

    public mixed $connection_timeout = 5





* Visibility: **public**


### $request_timeout

    public mixed $request_timeout = 3600





* Visibility: **public**


Methods
-------


### initiateSoapObject

    boolean TimeClock_ACTAtek::initiateSoapObject()





* Visibility: **protected**




### setSessionID

    boolean TimeClock_ACTAtek::setSessionID($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getSessionID

    boolean|integer TimeClock_ACTAtek::getSessionID()





* Visibility: **public**




### Login

    boolean TimeClock_ACTAtek::Login()





* Visibility: **public**




### refresh

    boolean TimeClock_ACTAtek::refresh()





* Visibility: **public**




### restart

    boolean TimeClock_ACTAtek::restart()





* Visibility: **public**




### testConnection

    boolean TimeClock_ACTAtek::testConnection()





* Visibility: **public**




### setFirmware

    boolean TimeClock_ACTAtek::setFirmware(null $file_name)





* Visibility: **public**


#### Arguments
* $file_name **null**



### getDate

    boolean|false|integer TimeClock_ACTAtek::getDate()





* Visibility: **public**




### setDate

    boolean TimeClock_ACTAtek::setDate(integer $epoch, null $time_zone)





* Visibility: **public**


#### Arguments
* $epoch **integer** - EPOCH
* $time_zone **null**



### getTimeZone

    boolean|false|integer TimeClock_ACTAtek::getTimeZone()





* Visibility: **public**




### setTimeZone

    boolean TimeClock_ACTAtek::setTimeZone(null $string)





* Visibility: **public**


#### Arguments
* $string **null**



### getSerialNumber

    boolean TimeClock_ACTAtek::getSerialNumber()





* Visibility: **public**




### getUser

    array|boolean TimeClock_ACTAtek::getUser(string $user_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID



### setUser

    boolean TimeClock_ACTAtek::setUser($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### getUserTemplate

    array|boolean TimeClock_ACTAtek::getUserTemplate(string $user_id, string $finger_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $finger_id **string** - UUID



### setUserTemplate

    boolean TimeClock_ACTAtek::setUserTemplate($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### deleteUser

    boolean TimeClock_ACTAtek::deleteUser(string $user_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID



### deleteUserTemplate

    boolean TimeClock_ACTAtek::deleteUserTemplate(string $user_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID



### setTrigger

    boolean TimeClock_ACTAtek::setTrigger($trigger_type, $trigger_name)





* Visibility: **public**


#### Arguments
* $trigger_type **mixed**
* $trigger_name **mixed**



### removeDuplicatePunches

    boolean TimeClock_ACTAtek::removeDuplicatePunches($arr, integer $threshold)





* Visibility: **public**


#### Arguments
* $arr **mixed**
* $threshold **integer**



### deleteAttendanceLog

    boolean TimeClock_ACTAtek::deleteAttendanceLog(integer $last_punch_epoch)





* Visibility: **public**


#### Arguments
* $last_punch_epoch **integer** - EPOCH



### getAttendanceLog

    array|boolean TimeClock_ACTAtek::getAttendanceLog(string $user_id, integer $last_punch_epoch, boolean $remove_duplicates, integer $remove_duplicate_threshold)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $last_punch_epoch **integer** - EPOCH
* $remove_duplicates **boolean**
* $remove_duplicate_threshold **integer**



### getType

    mixed TimeClock_Base::getType()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### setType

    boolean TimeClock_Base::setType($value)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $value **mixed**



### getIPAddress

    mixed TimeClock_Base::getIPAddress()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### setIPAddress

    boolean TimeClock_Base::setIPAddress($value)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $value **mixed**



### getPort

    mixed TimeClock_Base::getPort()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### setPort

    boolean TimeClock_Base::setPort($value)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $value **mixed**



### getPath

    mixed TimeClock_Base::getPath()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### setPath

    boolean TimeClock_Base::setPath($value)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $value **mixed**



### getUserName

    mixed TimeClock_Base::getUserName()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### setUserName

    boolean TimeClock_Base::setUserName($value)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $value **mixed**



### getPassword

    mixed TimeClock_Base::getPassword()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### setPassword

    boolean TimeClock_Base::setPassword($value)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $value **mixed**



### getFailedConnection

    boolean TimeClock_Base::getFailedConnection()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### setFailedConnection

    boolean TimeClock_Base::setFailedConnection($value)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $value **mixed**



### handleSoapFault

    boolean TimeClock_Base::handleSoapFault($result)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $result **mixed**



### setSoapObject

    boolean TimeClock_Base::setSoapObject(object $obj)





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)


#### Arguments
* $obj **object**



### getSoapObject

    boolean TimeClock_Base::getSoapObject()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### soapGetTypes

    mixed TimeClock_Base::soapGetTypes()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### soapGetFunctions

    mixed TimeClock_Base::soapGetFunctions()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)




### soapDebug

    mixed TimeClock_Base::soapDebug()





* Visibility: **public**
* This method is defined by [TimeClock_Base](TimeClock_Base)



