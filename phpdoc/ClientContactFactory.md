ClientContactFactory
===============






* Class name: ClientContactFactory
* Namespace: 
* Parent class: [Factory](Factory)





Properties
----------


### $table

    protected mixed $table = 'client_contact'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'client_contact_id_seq'





* Visibility: **protected**


### $client_obj

    protected mixed $client_obj = NULL





* Visibility: **protected**


### $name_validator_regex

    protected mixed $name_validator_regex = '/^[a-zA-Z- \.\'|\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $address_validator_regex

    protected mixed $address_validator_regex = '/^[a-zA-Z0-9-,_\/\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $city_validator_regex

    protected mixed $city_validator_regex = '/^[a-zA-Z0-9-,_\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $username_validator_regex

    public mixed $username_validator_regex = '/^[a-z0-9-_\.@\+]{1,250}$/i'





* Visibility: **public**


### $pobox_validator_regex

    protected mixed $pobox_validator_regex = '/^[P|p]*(OST|ost)*\.*\s*[O|o|0]*(ffice|FFICE)*\.*\s*[B|b][O|o|0][X|x]\s*(\d.)*/i'





* Visibility: **protected**


### $data

    public mixed $data = array()





* Visibility: **public**


### $old_data

    public mixed $old_data = array()





* Visibility: **public**


### $tmp_data

    public mixed $tmp_data = array()





* Visibility: **public**


### $enable_system_log_detail

    protected mixed $enable_system_log_detail = TRUE





* Visibility: **protected**


### $progress_bar_obj

    protected mixed $progress_bar_obj = NULL





* Visibility: **protected**


### $AMF_message_id

    protected mixed $AMF_message_id = NULL





* Visibility: **protected**


### $Validator

    public mixed $Validator = NULL





* Visibility: **public**


### $validate_only

    public mixed $validate_only = FALSE





* Visibility: **public**


### $is_valid

    private mixed $is_valid = FALSE





* Visibility: **private**


Methods
-------


### _getFactoryOptions

    boolean Factory::_getFactoryOptions(string $name, string|integer $parent)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $name **string**
* $parent **string|integer**



### _getVariableToFunctionMap

    boolean Factory::_getVariableToFunctionMap(array $data)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $data **array**



### getClientObject

    boolean|null ClientContactFactory::getClientObject()





* Visibility: **public**




### getClient

    boolean|mixed ClientContactFactory::getClient()





* Visibility: **public**




### setClient

    boolean ClientContactFactory::setClient($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getStatus

    integer ClientContactFactory::getStatus()





* Visibility: **public**




### setStatus

    boolean ClientContactFactory::setStatus($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getType

    integer ClientContactFactory::getType()





* Visibility: **public**




### setType

    boolean ClientContactFactory::setType($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getFullName

    boolean|string ClientContactFactory::getFullName(boolean $reverse)





* Visibility: **public**


#### Arguments
* $reverse **boolean**



### getFirstName

    boolean|mixed ClientContactFactory::getFirstName()





* Visibility: **public**




### setFirstName

    boolean ClientContactFactory::setFirstName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getFirstNameMetaphone

    boolean|mixed ClientContactFactory::getFirstNameMetaphone()





* Visibility: **public**




### setFirstNameMetaphone

    boolean ClientContactFactory::setFirstNameMetaphone($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getLastName

    boolean|mixed ClientContactFactory::getLastName()





* Visibility: **public**




### setLastName

    boolean ClientContactFactory::setLastName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getLastNameMetaphone

    boolean|mixed ClientContactFactory::getLastNameMetaphone()





* Visibility: **public**




### setLastNameMetaphone

    boolean ClientContactFactory::setLastNameMetaphone($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getAddress1

    boolean|mixed ClientContactFactory::getAddress1()





* Visibility: **public**




### setAddress1

    boolean ClientContactFactory::setAddress1($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getAddress2

    boolean|mixed ClientContactFactory::getAddress2()





* Visibility: **public**




### setAddress2

    boolean ClientContactFactory::setAddress2($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getAddress3

    boolean|mixed ClientContactFactory::getAddress3()





* Visibility: **public**




### setAddress3

    boolean ClientContactFactory::setAddress3($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getCity

    boolean|mixed ClientContactFactory::getCity()





* Visibility: **public**




### setCity

    boolean ClientContactFactory::setCity($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getProvince

    boolean|mixed ClientContactFactory::getProvince()





* Visibility: **public**




### setProvince

    boolean ClientContactFactory::setProvince($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getCountry

    boolean|mixed ClientContactFactory::getCountry()





* Visibility: **public**




### setCountry

    boolean ClientContactFactory::setCountry($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getInvoiceDistrict

    boolean|mixed ClientContactFactory::getInvoiceDistrict()





* Visibility: **public**




### setInvoiceDistrict

    boolean ClientContactFactory::setInvoiceDistrict($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getPostalCode

    boolean|mixed ClientContactFactory::getPostalCode()





* Visibility: **public**




### setPostalCode

    boolean ClientContactFactory::setPostalCode($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getLongitude

    boolean|float ClientContactFactory::getLongitude()





* Visibility: **public**




### setLongitude

    boolean ClientContactFactory::setLongitude($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getLatitude

    boolean|float ClientContactFactory::getLatitude()





* Visibility: **public**




### setLatitude

    boolean ClientContactFactory::setLatitude($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getWorkPhone

    boolean|mixed ClientContactFactory::getWorkPhone()





* Visibility: **public**




### setWorkPhone

    boolean ClientContactFactory::setWorkPhone($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getWorkPhoneExt

    boolean|mixed ClientContactFactory::getWorkPhoneExt()





* Visibility: **public**




### setWorkPhoneExt

    boolean ClientContactFactory::setWorkPhoneExt($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getMobilePhone

    boolean|mixed ClientContactFactory::getMobilePhone()





* Visibility: **public**




### setMobilePhone

    boolean ClientContactFactory::setMobilePhone($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getFaxPhone

    boolean|mixed ClientContactFactory::getFaxPhone()





* Visibility: **public**




### setFaxPhone

    boolean ClientContactFactory::setFaxPhone($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getEmail

    boolean|mixed ClientContactFactory::getEmail()





* Visibility: **public**




### setEmail

    boolean ClientContactFactory::setEmail($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### isUniqueTypeDefault

    boolean ClientContactFactory::isUniqueTypeDefault(string $client_id, integer $type_id)





* Visibility: **public**


#### Arguments
* $client_id **string** - UUID
* $type_id **integer**



### getDefault

    boolean ClientContactFactory::getDefault()





* Visibility: **public**




### setDefault

    boolean ClientContactFactory::setDefault($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOtherID1

    boolean|mixed ClientContactFactory::getOtherID1()





* Visibility: **public**




### setOtherID1

    boolean ClientContactFactory::setOtherID1($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOtherID2

    boolean|mixed ClientContactFactory::getOtherID2()





* Visibility: **public**




### setOtherID2

    boolean ClientContactFactory::setOtherID2($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOtherID3

    boolean|mixed ClientContactFactory::getOtherID3()





* Visibility: **public**




### setOtherID3

    boolean ClientContactFactory::setOtherID3($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOtherID4

    boolean|mixed ClientContactFactory::getOtherID4()





* Visibility: **public**




### setOtherID4

    boolean ClientContactFactory::setOtherID4($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getOtherID5

    boolean|mixed ClientContactFactory::getOtherID5()





* Visibility: **public**




### setOtherID5

    boolean ClientContactFactory::setOtherID5($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### isUniqueUserName

    boolean ClientContactFactory::isUniqueUserName($user_name)





* Visibility: **public**


#### Arguments
* $user_name **mixed**



### getUserName

    boolean|mixed ClientContactFactory::getUserName()





* Visibility: **public**




### setUserName

    boolean ClientContactFactory::setUserName($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### checkPassword

    boolean ClientContactFactory::checkPassword($password)





* Visibility: **public**


#### Arguments
* $password **mixed**



### getPassword

    boolean|mixed ClientContactFactory::getPassword()





* Visibility: **public**




### setPassword

    boolean ClientContactFactory::setPassword($password, null $password_confirm)





* Visibility: **public**


#### Arguments
* $password **mixed**
* $password_confirm **null**



### encryptPasswordResetKey

    string ClientContactFactory::encryptPasswordResetKey($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### checkPasswordResetKey

    boolean ClientContactFactory::checkPasswordResetKey($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### sendPasswordResetEmail

    boolean ClientContactFactory::sendPasswordResetEmail()





* Visibility: **public**




### getPasswordResetKey

    boolean|mixed ClientContactFactory::getPasswordResetKey()





* Visibility: **public**




### setPasswordResetKey

    boolean ClientContactFactory::setPasswordResetKey($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getPasswordResetDate

    boolean|mixed ClientContactFactory::getPasswordResetDate()





* Visibility: **public**




### setPasswordResetDate

    boolean ClientContactFactory::setPasswordResetDate($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getNote

    boolean|mixed ClientContactFactory::getNote()





* Visibility: **public**




### setNote

    boolean ClientContactFactory::setNote($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getCurrency

    boolean|mixed ClientContactFactory::getCurrency()





* Visibility: **public**




### setCurrency

    boolean ClientContactFactory::setCurrency($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getIncludeTaxPolicy

    array|boolean ClientContactFactory::getIncludeTaxPolicy()





* Visibility: **public**




### setIncludeTaxPolicy

    boolean ClientContactFactory::setIncludeTaxPolicy(string $ids)





* Visibility: **public**


#### Arguments
* $ids **string** - UUID



### getExcludeTaxPolicy

    array|boolean ClientContactFactory::getExcludeTaxPolicy()





* Visibility: **public**




### setExcludeTaxPolicy

    boolean ClientContactFactory::setExcludeTaxPolicy(string $ids)





* Visibility: **public**


#### Arguments
* $ids **string** - UUID



### getTag

    boolean|string ClientContactFactory::getTag()





* Visibility: **public**




### setTag

    boolean ClientContactFactory::setTag($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getEnableMinimumDataValidation

    boolean ClientContactFactory::getEnableMinimumDataValidation()





* Visibility: **public**




### setEnableMinimumDataValidation

    boolean ClientContactFactory::setEnableMinimumDataValidation($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### setEnableClearPasswordResetData

    boolean ClientContactFactory::setEnableClearPasswordResetData(boolean $value)





* Visibility: **public**


#### Arguments
* $value **boolean**



### getEnableClearPasswordResetData

    boolean ClientContactFactory::getEnableClearPasswordResetData()





* Visibility: **public**




### AddCompany

    array|boolean ClientContactFactory::AddCompany(integer $product_edition_id)





* Visibility: **public**


#### Arguments
* $product_edition_id **integer**



### Validate

    boolean ClientContactFactory::Validate(boolean $ignore_warning)





* Visibility: **public**


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean ClientContactFactory::preSave()





* Visibility: **public**




### postSave

    boolean ClientContactFactory::postSave()





* Visibility: **public**




### getMapURL

    boolean|string ClientContactFactory::getMapURL()





* Visibility: **public**




### setObjectFromArray

    boolean ClientContactFactory::setObjectFromArray($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### getObjectAsArray

    mixed ClientContactFactory::getObjectAsArray(null $include_columns)





* Visibility: **public**


#### Arguments
* $include_columns **null**



### addLog

    boolean ClientContactFactory::addLog($log_action)





* Visibility: **public**


#### Arguments
* $log_action **mixed**



### __construct

    mixed Factory::__construct()

Factory constructor.



* Visibility: **public**
* This method is defined by [Factory](Factory)




### getAMFMessageID

    boolean|null Factory::getAMFMessageID()

Used for updating progress bar for API calls.



* Visibility: **public**
* This method is defined by [Factory](Factory)




### setAMFMessageID

    boolean Factory::setAMFMessageID(string $id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $id **string** - UUID



### setProgressBarObject

    boolean Factory::setProgressBarObject(object $obj)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $obj **object**



### getProgressBarObject

    null|\ProgressBar Factory::getProgressBarObject()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setGenericObject

    boolean Factory::setGenericObject(object $obj, string $variable)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $obj **object**
* $variable **string**



### getGenericObject

    boolean Factory::getGenericObject(string $list_factory, string|integer $id, string $variable, string $list_factory_method, string $id_method)

Generic function to return and cache class objects
ListFactory, ListFactoryMethod, Variable, ID, IDMethod



* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $list_factory **string**
* $id **string|integer** - UUID
* $variable **string**
* $list_factory_method **string**
* $id_method **string**



### getCompanyGenericMapData

    mixed Factory::getCompanyGenericMapData(string $company_id, integer $object_type_id, string $id, string $variable)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $company_id **string** - UUID
* $object_type_id **integer**
* $id **string** - UUID
* $variable **string**



### getGenericDataValue

    boolean|mixed Factory::getGenericDataValue(string $name, $cast)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $name **string**
* $cast **mixed**



### setGenericDataValue

    boolean Factory::setGenericDataValue(string $name, mixed $data, $cast)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $name **string**
* $data **mixed**
* $cast **mixed**



### castGenericDataValue

    mixed Factory::castGenericDataValue($value, $cast)

Generic casting function that all set/get*() functions should pass through.

However for now lets wait until we have meta data from SQL schema so we can pass those datatypes directly into this.

* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $value **mixed** - mixed
* $cast **mixed** - string



### getGenericTempDataValue

    boolean Factory::getGenericTempDataValue(string $name)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $name **string**



### setGenericTempDataValue

    boolean Factory::setGenericTempDataValue(string $name, mixed $data)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $name **string**
* $data **mixed**



### getGenericOldDataValue

    boolean|mixed Factory::getGenericOldDataValue(string $name)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $name **string** - Gets data value from old_data array, or the original value in the database, prior to any changes currently in memory.



### getCache

    boolean|mixed Factory::getCache(string $cache_id, string $group_id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $cache_id **string**
* $group_id **string**



### saveCache

    boolean Factory::saveCache(mixed $data, string $cache_id, string $group_id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $data **mixed**
* $cache_id **string**
* $group_id **string**



### removeCache

    boolean Factory::removeCache(string $cache_id, string $group_id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $cache_id **string**
* $group_id **string**



### setCacheLifeTime

    boolean Factory::setCacheLifeTime(integer $secs)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $secs **integer**



### serializeRS

    string Factory::serializeRS(object $rs)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $rs **object**



### unserializeRS

    mixed Factory::unserializeRS(string $rs)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $rs **string**



### getTable

    boolean|string Factory::getTable(boolean $strip_quotes)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $strip_quotes **boolean**



### getColumn

    boolean|mixed Factory::getColumn(string $column)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $column **string**



### __toString

    boolean|string Factory::__toString()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### toBool

    integer Factory::toBool(string|integer|boolean $value)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $value **string|integer|boolean**



### fromBool

    boolean Factory::fromBool(string|integer|boolean $value)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $value **string|integer|boolean**



### isNew

    boolean Factory::isNew(boolean $force_lookup, string $id)

Determines if the data is new data, or updated data. Basically determines if a database INSERT or UPDATE SQL statement is generated.



* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $force_lookup **boolean**
* $id **string** - UUID



### getLabelId

    boolean|mixed|string Factory::getLabelId()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getId

    boolean|mixed Factory::getId()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setId

    boolean Factory::setId(string $id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $id **string** - UUID



### getEnableSystemLogDetail

    boolean Factory::getEnableSystemLogDetail()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setEnableSystemLogDetail

    boolean Factory::setEnableSystemLogDetail($bool)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $bool **mixed**



### getDeleted

    boolean Factory::getDeleted()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setDeleted

    boolean Factory::setDeleted(boolean $bool)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $bool **boolean**



### getCreatedDate

    integer Factory::getCreatedDate()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setCreatedDate

    boolean Factory::setCreatedDate(integer $epoch)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $epoch **integer** - EPOCH



### getCreatedBy

    boolean|mixed Factory::getCreatedBy()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setCreatedBy

    boolean Factory::setCreatedBy(string $id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $id **string** - UUID



### getUpdatedDate

    integer Factory::getUpdatedDate()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setUpdatedDate

    boolean|integer|null|string Factory::setUpdatedDate(integer $epoch)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $epoch **integer** - EPOCH



### getUpdatedBy

    boolean|mixed Factory::getUpdatedBy()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setUpdatedBy

    boolean|null Factory::setUpdatedBy(string $id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $id **string** - UUID



### getDeletedDate

    boolean|mixed Factory::getDeletedDate()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setDeletedDate

    boolean Factory::setDeletedDate(integer $epoch)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $epoch **integer** - EPOCH



### getDeletedBy

    boolean|mixed Factory::getDeletedBy()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setDeletedBy

    boolean|null Factory::setDeletedBy(string $id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $id **string** - UUID



### setIsValid

    boolean Factory::setIsValid(boolean $is_valid)

Sets the is_valid flag, mostly used to set it to FALSE to force a full re-validation.

Required because $this->is_valid is a private variable and should stay that way.

* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $is_valid **boolean**



### setCreatedAndUpdatedColumns

    boolean Factory::setCreatedAndUpdatedColumns(array $data, array $variable_to_function_map)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $data **array**
* $variable_to_function_map **array**



### getCreatedAndUpdatedColumns

    boolean Factory::getCreatedAndUpdatedColumns(array $data, null $include_columns)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $data **array**
* $include_columns **null**



### getPermissionColumns

    boolean Factory::getPermissionColumns(array $data, string $object_user_id, string $created_by_id, string $permission_children_ids, array $include_columns)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $data **array**
* $object_user_id **string** - UUID
* $created_by_id **string** - UUID
* $permission_children_ids **string** - UUID
* $include_columns **array**



### getOptions

    array|boolean Factory::getOptions(string $name, string|integer $parent)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $name **string**
* $parent **string|integer**



### getVariableToFunctionMap

    array|boolean Factory::getVariableToFunctionMap(array $data)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $data **array**



### getRecordCount

    integer|boolean Factory::getRecordCount()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getCurrentRow

    integer|boolean Factory::getCurrentRow(integer $offset)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $offset **integer**



### setQueryStatementTimeout

    boolean Factory::setQueryStatementTimeout(null $milliseconds)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $milliseconds **null**



### getRecordSetColumnList

    array|boolean Factory::getRecordSetColumnList(object $rs)





* Visibility: **private**
* This method is defined by [Factory](Factory)


#### Arguments
* $rs **object**



### castInteger

    boolean|integer|string Factory::castInteger(integer|string $int, string $type)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $int **integer|string**
* $type **string**



### getListSQL

    boolean|integer|string|array Factory::getListSQL(array|string|integer $array, array $ph, string|boolean $cast)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $array **array|string|integer**
* $ph **array**
* $cast **string|boolean**



### getDateRangeSQL

    boolean|string Factory::getDateRangeSQL(string $str, string $column, string $format, boolean $include_blank_dates)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $str **string**
* $column **string**
* $format **string**
* $include_blank_dates **boolean**



### handleSQLSyntax

    string Factory::handleSQLSyntax(string $arg)

SQL where clause Syntax:
  or % as wildcard.

"<query>" as exact match, no default wildcard and no metaphone

Handles '*' and '%' as wildcards, defaults to wildcard on the end always.
If no wildcard is to be added, the last character should be |

* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $arg **string**



### stripSQLSyntax

    mixed Factory::stripSQLSyntax(string $arg)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $arg **string**



### getSQLToTimeStampFunction

    string Factory::getSQLToTimeStampFunction()





* Visibility: **protected**
* This method is defined by [Factory](Factory)




### getDatabaseType

    string Factory::getDatabaseType()





* Visibility: **protected**
* This method is defined by [Factory](Factory)




### getGEOMAsTextFunction

    string Factory::getGEOMAsTextFunction(string $sql)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $sql **string**



### getSQLToEpochFunction

    string Factory::getSQLToEpochFunction(string $sql)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $sql **string**



### getSQLToTimeFunction

    string Factory::getSQLToTimeFunction(string $sql)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $sql **string**



### getSQLStringAggregate

    string Factory::getSQLStringAggregate(string $sql, string $glue)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $sql **string**
* $glue **string**



### getWhereClauseSQL

    null|string Factory::getWhereClauseSQL(array|string $columns, array|string $args, string $type, array $ph, string $query_stub, boolean $and)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $columns **array|string**
* $args **array|string**
* $type **string**
* $ph **array**
* $query_stub **string**
* $and **boolean**



### parseColumnName

    boolean|string Factory::parseColumnName(string $column)





* Visibility: **private**
* This method is defined by [Factory](Factory)


#### Arguments
* $column **string**



### getWhereSQL

    boolean|string Factory::getWhereSQL(array $array, boolean $append_where)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $array **array**
* $append_where **boolean**



### getColumnsFromAliases

    array Factory::getColumnsFromAliases(array $columns, array $aliases)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $columns **array**
* $aliases **array**



### convertFlexArray

    array Factory::convertFlexArray(array $array)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $array **array**



### getValidSQLColumns

    array Factory::getValidSQLColumns(array $array, boolean $strict, array $additional_fields)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $array **array**
* $strict **boolean**
* $additional_fields **array**



### getSortSQL

    boolean|string Factory::getSortSQL(array $array, boolean $strict, array $additional_fields)





* Visibility: **protected**
* This method is defined by [Factory](Factory)


#### Arguments
* $array **array**
* $strict **boolean**
* $additional_fields **array**



### getColumnList

    array|boolean Factory::getColumnList()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getEmptyRecordSet

    mixed Factory::getEmptyRecordSet(string $id)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $id **string** - UUID



### getUpdateQuery

    boolean Factory::getUpdateQuery()





* Visibility: **private**
* This method is defined by [Factory](Factory)




### getInsertQuery

    mixed Factory::getInsertQuery()





* Visibility: **private**
* This method is defined by [Factory](Factory)




### StartTransaction

    mixed Factory::StartTransaction()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### FailTransaction

    mixed Factory::FailTransaction()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### CommitTransaction

    mixed Factory::CommitTransaction()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### setTransactionMode

    mixed Factory::setTransactionMode(string $mode)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $mode **string**



### getTransactionMode

    string Factory::getTransactionMode()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### isValid

    boolean Factory::isValid(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $ignore_warning **boolean**



### isWarning

    boolean Factory::isWarning()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getSequenceName

    boolean Factory::getSequenceName()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getNextInsertId

    boolean|string Factory::getNextInsertId()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### ExecuteSQL

    boolean Factory::ExecuteSQL(string $query, array $ph, integer $limit, integer $page)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $query **string**
* $ph **array**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination



### RetryExecuteSQL

    boolean Factory::RetryExecuteSQL(string $query, array $ph, integer $retry_max_attempts, integer $sleep)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $query **string**
* $ph **array**
* $retry_max_attempts **integer**
* $sleep **integer**



### getDataDifferences

    array Factory::getDataDifferences()

Returns the differences in data from the DB vs the in-memory object, so the data will be the OLD data. Used in Validation/postSave() functions to determine if a field has changed or not.



* Visibility: **public**
* This method is defined by [Factory](Factory)




### isDataDifferent

    boolean Factory::isDataDifferent($key, $data_diff, null $type_id, null $new_data)

Used to check the differences between a single key in the $old_data vs. $data arrays.

This is especially important to use when trying to see if a date or timestamp field in the DB has changed, as they need to be handled in special ways.

* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $key **mixed** - string
* $data_diff **mixed** - array
* $type_id **null** - string
* $new_data **null** - mixed



### Save

    boolean|integer|string Factory::Save(boolean $reset_data, boolean $force_lookup)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $reset_data **boolean**
* $force_lookup **boolean**



### Delete

    boolean Factory::Delete()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getIDSByListFactory

    array|boolean Factory::getIDSByListFactory(object $lf)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $lf **object**



### bulkDelete

    boolean Factory::bulkDelete(string|array $ids)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $ids **string|array** - UUID



### clearGeoCode

    boolean Factory::clearGeoCode(array $data_diff)





* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $data_diff **array**



### clearNonMappedData

    array|null Factory::clearNonMappedData(array|null $data)

Removes array elements from $data that are not in the function map.



* Visibility: **public**
* This method is defined by [Factory](Factory)


#### Arguments
* $data **array|null**



### clearData

    boolean Factory::clearData()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### clearOldData

    boolean Factory::clearOldData()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getIterator

    \FactoryListIterator Factory::getIterator()





* Visibility: **public**
* This method is defined by [Factory](Factory)




### getCurrent

    mixed Factory::getCurrent()





* Visibility: **public**
* This method is defined by [Factory](Factory)



