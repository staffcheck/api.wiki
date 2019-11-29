EFT
===============






* Class name: EFT
* Namespace: 





Properties
----------


### $file_format_options

    public mixed $file_format_options = array('1464', '105', 'HSBC', 'BEANSTREAM', 'ACH')





* Visibility: **public**


### $file_format

    public mixed $file_format = NULL





* Visibility: **public**


### $line_ending

    public mixed $line_ending = "\r\n"





* Visibility: **public**


### $file_prefix_data

    public mixed $file_prefix_data = NULL





* Visibility: **public**


### $file_postfix_data

    public mixed $file_postfix_data = NULL





* Visibility: **public**


### $header_data

    public mixed $header_data = NULL





* Visibility: **public**


### $data

    public mixed $data = NULL





* Visibility: **public**


### $compiled_data

    public mixed $compiled_data = NULL





* Visibility: **public**


Methods
-------


### __construct

    mixed EFT::__construct(null $options)

EFT constructor.



* Visibility: **public**


#### Arguments
* $options **null**



### removeDecimal

    mixed EFT::removeDecimal($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### toJulian

    string EFT::toJulian(integer $epoch)





* Visibility: **public**


#### Arguments
* $epoch **integer** - EPOCH



### isAlphaNumeric

    boolean EFT::isAlphaNumeric($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### isNumeric

    boolean EFT::isNumeric($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### isFloat

    boolean EFT::isFloat($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getFilePrefixData

    boolean|null EFT::getFilePrefixData()





* Visibility: **public**




### setFilePrefixData

    boolean EFT::setFilePrefixData($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### getFilePostfixData

    boolean|null EFT::getFilePostfixData()





* Visibility: **public**




### setFilePostfixData

    boolean EFT::setFilePostfixData($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### getFileFormat

    boolean|null EFT::getFileFormat()





* Visibility: **public**




### setFileFormat

    boolean EFT::setFileFormat($format)





* Visibility: **public**


#### Arguments
* $format **mixed**



### getBusinessNumber

    mixed EFT::getBusinessNumber()





* Visibility: **public**




### setBusinessNumber

    boolean EFT::setBusinessNumber($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOriginatorID

    mixed EFT::getOriginatorID()





* Visibility: **public**




### setOriginatorID

    boolean EFT::setOriginatorID($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOriginatorShortName

    mixed EFT::getOriginatorShortName()





* Visibility: **public**




### setOriginatorShortName

    boolean EFT::setOriginatorShortName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getFileCreationNumber

    mixed EFT::getFileCreationNumber()





* Visibility: **public**




### setFileCreationNumber

    boolean EFT::setFileCreationNumber($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getInitialEntryNumber

    mixed EFT::getInitialEntryNumber()





* Visibility: **public**




### setInitialEntryNumber

    boolean EFT::setInitialEntryNumber($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getFileCreationDate

    mixed EFT::getFileCreationDate()





* Visibility: **public**




### setFileCreationDate

    boolean EFT::setFileCreationDate($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getDataCenter

    mixed EFT::getDataCenter()





* Visibility: **public**




### setDataCenter

    boolean EFT::setDataCenter($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getDataCenterName

    mixed EFT::getDataCenterName()





* Visibility: **public**




### setDataCenterName

    boolean EFT::setDataCenterName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getCurrencyISOCode

    mixed EFT::getCurrencyISOCode()





* Visibility: **public**




### setCurrencyISOCode

    boolean EFT::setCurrencyISOCode($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBatchBusinessNumber

    boolean EFT::getBatchBusinessNumber()





* Visibility: **public**




### setBatchBusinessNumber

    boolean EFT::setBatchBusinessNumber($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBatchServiceCode

    string EFT::getBatchServiceCode()





* Visibility: **public**




### setBatchServiceCode

    boolean EFT::setBatchServiceCode($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBatchEntryDescription

    string EFT::getBatchEntryDescription()





* Visibility: **public**




### setBatchEntryDescription

    boolean EFT::setBatchEntryDescription($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOtherData

    boolean EFT::getOtherData($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### setOtherData

    boolean EFT::setOtherData($key, $value)





* Visibility: **public**


#### Arguments
* $key **mixed**
* $value **mixed**



### usortByBusinessNumberAndServiceCodeAndEntryDescriptionAndDueDateAndType

    integer EFT::usortByBusinessNumberAndServiceCodeAndEntryDescriptionAndDueDateAndType($a, $b)





* Visibility: **private**


#### Arguments
* $a **mixed**
* $b **mixed**



### sortRecords

    boolean EFT::sortRecords()





* Visibility: **private**




### setRecord

    boolean EFT::setRecord(object $obj)





* Visibility: **public**


#### Arguments
* $obj **object**



### padRecord

    string EFT::padRecord($value, $length, $type)





* Visibility: **public**


#### Arguments
* $value **mixed**
* $length **mixed**
* $type **mixed**



### padLine

    string EFT::padLine($line, $length, $include_line_ending)





* Visibility: **public**


#### Arguments
* $line **mixed**
* $length **mixed**
* $include_line_ending **mixed**



### getCompiledData

    boolean|string EFT::getCompiledData()





* Visibility: **public**




### compile

    boolean EFT::compile()





* Visibility: **public**




### save

    boolean EFT::save($file_name)





* Visibility: **public**


#### Arguments
* $file_name **mixed**


