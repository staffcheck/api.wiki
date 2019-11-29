EFT_record
===============






* Class name: EFT_record
* Namespace: 
* Parent class: [EFT](EFT)





Properties
----------


### $record_data

    public mixed $record_data = NULL





* Visibility: **public**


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
* This method is defined by [EFT](EFT)


#### Arguments
* $options **null**



### getType

    boolean|string EFT_record::getType()





* Visibility: **public**




### setType

    boolean EFT_record::setType($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getCPACode

    boolean EFT_record::getCPACode()





* Visibility: **public**




### setCPACode

    boolean EFT_record::setCPACode($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getAmount

    boolean EFT_record::getAmount()





* Visibility: **public**




### setAmount

    boolean EFT_record::setAmount($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getDueDate

    boolean EFT_record::getDueDate()





* Visibility: **public**




### setDueDate

    boolean EFT_record::setDueDate($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBusinessNumber

    mixed EFT::getBusinessNumber()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setBusinessNumber

    boolean EFT::setBusinessNumber($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getServiceCode

    string EFT_record::getServiceCode()





* Visibility: **public**




### setServiceCode

    boolean EFT_record::setServiceCode($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getEntryDescription

    string EFT_record::getEntryDescription()





* Visibility: **public**




### setEntryDescription

    boolean EFT_record::setEntryDescription($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getBatchKey

    string EFT_record::getBatchKey()





* Visibility: **public**




### getInstitution

    boolean EFT_record::getInstitution()





* Visibility: **public**




### setInstitution

    boolean EFT_record::setInstitution($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getTransit

    boolean EFT_record::getTransit()





* Visibility: **public**




### setTransit

    boolean EFT_record::setTransit($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getAccount

    boolean EFT_record::getAccount()





* Visibility: **public**




### setAccount

    boolean EFT_record::setAccount($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOriginatorShortName

    mixed EFT::getOriginatorShortName()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setOriginatorShortName

    boolean EFT::setOriginatorShortName($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getName

    boolean EFT_record::getName()





* Visibility: **public**




### setName

    boolean EFT_record::setName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOriginatorLongName

    boolean EFT_record::getOriginatorLongName()





* Visibility: **public**




### setOriginatorLongName

    boolean EFT_record::setOriginatorLongName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOriginatorReferenceNumber

    boolean EFT_record::getOriginatorReferenceNumber()





* Visibility: **public**




### setOriginatorReferenceNumber

    boolean EFT_record::setOriginatorReferenceNumber($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getReturnInstitution

    boolean EFT_record::getReturnInstitution()





* Visibility: **public**




### setReturnInstitution

    boolean EFT_record::setReturnInstitution($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getReturnTransit

    boolean EFT_record::getReturnTransit()





* Visibility: **public**




### setReturnTransit

    boolean EFT_record::setReturnTransit($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getReturnAccount

    boolean EFT_record::getReturnAccount()





* Visibility: **public**




### setReturnAccount

    boolean EFT_record::setReturnAccount($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOtherData

    boolean EFT::getOtherData($key)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $key **mixed**



### setOtherData

    boolean EFT::setOtherData($key, $value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $key **mixed**
* $value **mixed**



### removeDecimal

    mixed EFT::removeDecimal($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### toJulian

    string EFT::toJulian(integer $epoch)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $epoch **integer** - EPOCH



### isAlphaNumeric

    boolean EFT::isAlphaNumeric($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### isNumeric

    boolean EFT::isNumeric($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### isFloat

    boolean EFT::isFloat($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getFilePrefixData

    boolean|null EFT::getFilePrefixData()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setFilePrefixData

    boolean EFT::setFilePrefixData($data)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $data **mixed**



### getFilePostfixData

    boolean|null EFT::getFilePostfixData()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setFilePostfixData

    boolean EFT::setFilePostfixData($data)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $data **mixed**



### getFileFormat

    boolean|null EFT::getFileFormat()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setFileFormat

    boolean EFT::setFileFormat($format)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $format **mixed**



### getOriginatorID

    mixed EFT::getOriginatorID()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setOriginatorID

    boolean EFT::setOriginatorID($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getFileCreationNumber

    mixed EFT::getFileCreationNumber()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setFileCreationNumber

    boolean EFT::setFileCreationNumber($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getInitialEntryNumber

    mixed EFT::getInitialEntryNumber()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setInitialEntryNumber

    boolean EFT::setInitialEntryNumber($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getFileCreationDate

    mixed EFT::getFileCreationDate()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setFileCreationDate

    boolean EFT::setFileCreationDate($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getDataCenter

    mixed EFT::getDataCenter()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setDataCenter

    boolean EFT::setDataCenter($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getDataCenterName

    mixed EFT::getDataCenterName()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setDataCenterName

    boolean EFT::setDataCenterName($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getCurrencyISOCode

    mixed EFT::getCurrencyISOCode()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setCurrencyISOCode

    boolean EFT::setCurrencyISOCode($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getBatchBusinessNumber

    boolean EFT::getBatchBusinessNumber()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setBatchBusinessNumber

    boolean EFT::setBatchBusinessNumber($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getBatchServiceCode

    string EFT::getBatchServiceCode()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setBatchServiceCode

    boolean EFT::setBatchServiceCode($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### getBatchEntryDescription

    string EFT::getBatchEntryDescription()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### setBatchEntryDescription

    boolean EFT::setBatchEntryDescription($value)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**



### usortByBusinessNumberAndServiceCodeAndEntryDescriptionAndDueDateAndType

    integer EFT::usortByBusinessNumberAndServiceCodeAndEntryDescriptionAndDueDateAndType($a, $b)





* Visibility: **private**
* This method is defined by [EFT](EFT)


#### Arguments
* $a **mixed**
* $b **mixed**



### sortRecords

    boolean EFT::sortRecords()





* Visibility: **private**
* This method is defined by [EFT](EFT)




### setRecord

    boolean EFT::setRecord(object $obj)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $obj **object**



### padRecord

    string EFT::padRecord($value, $length, $type)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $value **mixed**
* $length **mixed**
* $type **mixed**



### padLine

    string EFT::padLine($line, $length, $include_line_ending)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $line **mixed**
* $length **mixed**
* $include_line_ending **mixed**



### getCompiledData

    boolean|string EFT::getCompiledData()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### compile

    boolean EFT::compile()





* Visibility: **public**
* This method is defined by [EFT](EFT)




### save

    boolean EFT::save($file_name)





* Visibility: **public**
* This method is defined by [EFT](EFT)


#### Arguments
* $file_name **mixed**


