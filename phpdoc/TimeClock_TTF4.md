TimeClock_TTF4
===============






* Class name: TimeClock_TTF4
* Namespace: 
* Parent class: [TimeClock_TTA8](TimeClock_TTA8)





Properties
----------


### $soap_obj

    public mixed $soap_obj = NULL





* Visibility: **public**


### $wsdl

    public mixed $wsdl = 'TTA8.wsdl'





* Visibility: **public**


### $firmware_file

    public mixed $firmware_file = 'ttf4.firmware'





* Visibility: **public**


### $firmware_files

    public mixed $firmware_files = array('0300' => array('tta8.0300_2_0a.firmware', 'tta8.0300_2_0b.firmware'), '0500' => array())





* Visibility: **public**


### $firmware_version

    public mixed $firmware_version = '2.0'





* Visibility: **public**


### $mode_flag_map

    public mixed $mode_flag_map = array(1 => array(array('name' => '~PIN2Width', 'value' => 9), array('name' => '~MustChoiceInOut', 'value' => 0), array('name' => 'WorkCode', 'value' => 0), array('name' => '~ExtendFmt', 'value' => 1), array('name' => '~LockFunOn', 'value' => 2), array('name' => '~UserExtFmt', 'value' => 1), array('name' => 'GVS', 'value' => 0), array('name' => 'ShowScore', 'value' => 1), array('name' => 'State0', 'value' => 'In'), array('name' => 'State1', 'value' => 'Out'), array('name' => 'State2', 'value' => ''), array('name' => 'State3', 'value' => ''), array('name' => 'State4', 'value' => ''), array('name' => 'State5', 'value' => ''), array('name' => 'State0ExtraField', 'value' => '1'), array('name' => 'State1ExtraField', 'value' => '0'), array('name' => 'State2ExtraField', 'value' => '0'), array('name' => 'State3ExtraField', 'value' => '1'), array('name' => 'State4ExtraField', 'value' => '0'), array('name' => 'State5ExtraField', 'value' => '1'), array('name' => 'ExtraField0', 'value' => ''), array('name' => 'ExtraField1', 'value' => ''), array('name' => 'ExtraField2', 'value' => ''), array('name' => 'ExtraField3', 'value' => ''), array('name' => 'ExtraField4', 'value' => ''), array('name' => 'ExtraField5', 'value' => ''), array('name' => 'ExtraField6', 'value' => ''), array('name' => 'ExtraField7', 'value' => ''), array('name' => 'ExtraField8', 'value' => ''), array('name' => 'ExtraField9', 'value' => '')), 2 => array(array('name' => '~MustChoiceInOut', 'value' => 1)), 4 => array(array('name' => 'State1', 'value' => '')), 8 => array(array('name' => 'State2', 'value' => 'Break Out'), array('name' => 'State3', 'value' => 'Break In')), 16 => array(array('name' => 'State4', 'value' => 'Lunch Out'), array('name' => 'State5', 'value' => 'Lunch In')), 32 => array(array('name' => 'ExtraField0', 'value' => 'Branch?'), array('name' => '~ExtendFmt', 'value' => 1)), 64 => array(array('name' => 'ExtraField1', 'value' => 'Department?'), array('name' => '~ExtendFmt', 'value' => 1)), 128 => array(array('name' => 'ExtraField2', 'value' => 'Job?'), array('name' => '~ExtendFmt', 'value' => 1)), 256 => array(array('name' => 'ExtraField3', 'value' => 'Task?'), array('name' => '~ExtendFmt', 'value' => 1)), 512 => array(array('name' => 'ExtraField4', 'value' => 'Quantity?'), array('name' => '~ExtendFmt', 'value' => 1)), 1024 => array(array('name' => 'ExtraField5', 'value' => 'Bad Quantity?'), array('name' => '~ExtendFmt', 'value' => 1)), 32768 => array(array('name' => 'GVS1', 'value' => 9)), 65536 => array(array('name' => 'GVS1', 'value' => 10)), 131072 => array(array('name' => 'GVS1', 'value' => 8)), 262144 => array(array('name' => 'GVS1', 'value' => 11)))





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

    boolean TimeClock_TTA8::initiateSoapObject()





* Visibility: **protected**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### getModeFlagMap

    array TimeClock_TTA8::getModeFlagMap()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### refresh

    boolean TimeClock_TTA8::refresh()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### restart

    boolean TimeClock_TTA8::restart()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### testConnection

    boolean TimeClock_TTA8::testConnection()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### generateOEMCode

    boolean|string TimeClock_TTA8::generateOEMCode($oem_code_arr)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $oem_code_arr **mixed**



### parseOEMCode

    array TimeClock_TTA8::parseOEMCode($oem_code)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $oem_code **mixed**



### setFirmwareVersion

    boolean TimeClock_TTA8::setFirmwareVersion(null $version)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $version **null**



### getFirmwareVersion

    mixed|string TimeClock_TTA8::getFirmwareVersion()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### getHardwareVersion

    mixed|string TimeClock_TTA8::getHardwareVersion()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### setFirmware

    boolean TimeClock_TTA8::setFirmware(null $file_name)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $file_name **null**



### getDate

    boolean|false|integer TimeClock_TTA8::getDate()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### setDate

    boolean TimeClock_TTA8::setDate(integer $epoch, null $time_zone)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $epoch **integer** - EPOCH
* $time_zone **null**



### getSerialNumber

    array|boolean TimeClock_TTA8::getSerialNumber()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### getOption

    array|boolean TimeClock_TTA8::getOption($name)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $name **mixed**



### setOption

    boolean TimeClock_TTA8::setOption($name, $value)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $name **mixed**
* $value **mixed**



### getUser

    array|boolean TimeClock_TTA8::getUser(string $user_id)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $user_id **string** - UUID



### setUser

    boolean TimeClock_TTA8::setUser($data)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $data **mixed**



### getUserTemplate

    array|boolean TimeClock_TTA8::getUserTemplate(string $user_id, string $finger_id)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $user_id **string** - UUID
* $finger_id **string** - UUID



### setUserTemplate

    boolean TimeClock_TTA8::setUserTemplate($data)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $data **mixed**



### deleteUser

    boolean TimeClock_TTA8::deleteUser(string $user_id)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $user_id **string** - UUID



### deleteUserTemplate

    boolean TimeClock_TTA8::deleteUserTemplate(string $user_id)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $user_id **string** - UUID



### clearData

    boolean TimeClock_TTA8::clearData($number)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $number **mixed**



### clearAttendanceLog

    boolean TimeClock_TTA8::clearAttendanceLog()





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)




### removeDuplicatePunches

    boolean TimeClock_TTA8::removeDuplicatePunches($arr, integer $threshold)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


#### Arguments
* $arr **mixed**
* $threshold **integer**



### getAttendanceLog

    array|boolean TimeClock_TTA8::getAttendanceLog(string $user_id, integer $last_punch_epoch, boolean $remove_duplicates, integer $remove_duplicate_threshold)





* Visibility: **public**
* This method is defined by [TimeClock_TTA8](TimeClock_TTA8)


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



