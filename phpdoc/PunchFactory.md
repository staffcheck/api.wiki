PunchFactory
===============






* Class name: PunchFactory
* Namespace: 
* Parent class: [Factory](Factory)





Properties
----------


### $table

    protected mixed $table = 'punch'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'punch_id_seq'





* Visibility: **protected**


### $punch_control_obj

    public mixed $punch_control_obj = NULL





* Visibility: **public**


### $previous_punch_obj

    public mixed $previous_punch_obj = NULL





* Visibility: **public**


### $schedule_obj

    protected mixed $schedule_obj = NULL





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



### getPunchControlObject

    boolean PunchFactory::getPunchControlObject()





* Visibility: **public**




### getScheduleObject

    boolean PunchFactory::getScheduleObject()





* Visibility: **public**




### getUserObject

    boolean PunchFactory::getUserObject()





* Visibility: **public**




### getPreviousPunchObject

    boolean|null PunchFactory::getPreviousPunchObject(integer $epoch, boolean $user_id, boolean $ignore_future_punches)





* Visibility: **public**


#### Arguments
* $epoch **integer** - EPOCH
* $user_id **boolean**
* $ignore_future_punches **boolean**



### getNextPunchControlID

    boolean|mixed PunchFactory::getNextPunchControlID()





* Visibility: **public**




### getUser

    boolean|mixed PunchFactory::getUser()





* Visibility: **public**




### setUser

    boolean PunchFactory::setUser($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### findPunchControlID

    boolean|mixed PunchFactory::findPunchControlID()





* Visibility: **public**




### getPunchControlID

    boolean|mixed PunchFactory::getPunchControlID()





* Visibility: **public**




### setPunchControlID

    boolean PunchFactory::setPunchControlID($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getTransfer

    boolean PunchFactory::getTransfer()





* Visibility: **public**




### setTransfer

    boolean PunchFactory::setTransfer($value, null $time_stamp)





* Visibility: **public**


#### Arguments
* $value **mixed**
* $time_stamp **null**



### getNextStatus

    integer PunchFactory::getNextStatus()





* Visibility: **public**




### getStatus

    boolean|integer PunchFactory::getStatus()





* Visibility: **public**




### setStatus

    boolean PunchFactory::setStatus($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getNextType

    integer PunchFactory::getNextType(integer $epoch)





* Visibility: **public**


#### Arguments
* $epoch **integer** - EPOCH



### getTypeCode

    boolean|string PunchFactory::getTypeCode()





* Visibility: **public**




### getType

    boolean|integer PunchFactory::getType()





* Visibility: **public**




### setType

    boolean PunchFactory::setType($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getStation

    boolean|mixed PunchFactory::getStation()





* Visibility: **public**




### setStation

    boolean PunchFactory::setStation($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### roundTimeStamp

    boolean|integer|mixed PunchFactory::roundTimeStamp(integer $epoch)





* Visibility: **public**


#### Arguments
* $epoch **integer** - EPOCH



### getTimeStamp

    boolean|integer PunchFactory::getTimeStamp(boolean $raw)





* Visibility: **public**


#### Arguments
* $raw **boolean**



### setTimeStamp

    boolean PunchFactory::setTimeStamp($value, boolean $enable_rounding)





* Visibility: **public**


#### Arguments
* $value **mixed**
* $enable_rounding **boolean**



### getOriginalTimeStamp

    boolean|integer PunchFactory::getOriginalTimeStamp(boolean $raw)





* Visibility: **public**


#### Arguments
* $raw **boolean**



### setOriginalTimeStamp

    boolean PunchFactory::setOriginalTimeStamp($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getActualTimeStamp

    boolean|integer PunchFactory::getActualTimeStamp(boolean $raw)





* Visibility: **public**


#### Arguments
* $raw **boolean**



### setActualTimeStamp

    boolean PunchFactory::setActualTimeStamp($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getLongitude

    boolean|float PunchFactory::getLongitude()





* Visibility: **public**




### setLongitude

    boolean PunchFactory::setLongitude($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getLatitude

    boolean|float PunchFactory::getLatitude()





* Visibility: **public**




### setLatitude

    boolean PunchFactory::setLatitude($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getPositionAccuracy

    boolean|float PunchFactory::getPositionAccuracy()





* Visibility: **public**




### setPositionAccuracy

    boolean PunchFactory::setPositionAccuracy($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getScheduleID

    boolean PunchFactory::getScheduleID()





* Visibility: **public**




### setScheduleID

    boolean PunchFactory::setScheduleID($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### findScheduleID

    boolean PunchFactory::findScheduleID(integer $epoch, string $user_id)





* Visibility: **public**


#### Arguments
* $epoch **integer** - EPOCH
* $user_id **string** - UUID



### getEnableCalcSystemTotalTime

    boolean PunchFactory::getEnableCalcSystemTotalTime()





* Visibility: **public**




### setEnableCalcSystemTotalTime

    boolean PunchFactory::setEnableCalcSystemTotalTime($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnableCalcWeeklySystemTotalTime

    boolean PunchFactory::getEnableCalcWeeklySystemTotalTime()





* Visibility: **public**




### setEnableCalcWeeklySystemTotalTime

    boolean PunchFactory::setEnableCalcWeeklySystemTotalTime($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnableCalcException

    boolean PunchFactory::getEnableCalcException()





* Visibility: **public**




### setEnableCalcException

    boolean PunchFactory::setEnableCalcException($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnablePreMatureException

    boolean PunchFactory::getEnablePreMatureException()





* Visibility: **public**




### setEnablePreMatureException

    boolean PunchFactory::setEnablePreMatureException($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnableCalcUserDateTotal

    boolean PunchFactory::getEnableCalcUserDateTotal()





* Visibility: **public**




### setEnableCalcUserDateTotal

    boolean PunchFactory::setEnableCalcUserDateTotal($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnableCalcUserDateID

    boolean PunchFactory::getEnableCalcUserDateID()





* Visibility: **public**




### setEnableCalcUserDateID

    boolean PunchFactory::setEnableCalcUserDateID($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnableCalcTotalTime

    boolean PunchFactory::getEnableCalcTotalTime()





* Visibility: **public**




### setEnableCalcTotalTime

    boolean PunchFactory::setEnableCalcTotalTime($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnableAutoTransfer

    boolean PunchFactory::getEnableAutoTransfer()





* Visibility: **public**




### setEnableAutoTransfer

    boolean PunchFactory::setEnableAutoTransfer($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getEnableSplitAtMidnight

    boolean PunchFactory::getEnableSplitAtMidnight()





* Visibility: **public**




### setEnableSplitAtMidnight

    boolean PunchFactory::setEnableSplitAtMidnight($bool)





* Visibility: **public**


#### Arguments
* $bool **mixed**



### getScheduleWindowTime

    boolean PunchFactory::getScheduleWindowTime()





* Visibility: **public**




### inScheduleStartStopWindow

    boolean PunchFactory::inScheduleStartStopWindow(integer $epoch, integer $status_id)





* Visibility: **public**


#### Arguments
* $epoch **integer** - EPOCH
* $status_id **integer**



### inMealPolicyWindow

    boolean PunchFactory::inMealPolicyWindow(integer $current_epoch, integer $previous_epoch, null $previous_punch_status)





* Visibility: **public**


#### Arguments
* $current_epoch **integer** - EPOCH
* $previous_epoch **integer** - EPOCH
* $previous_punch_status **null**



### inBreakPolicyWindow

    boolean PunchFactory::inBreakPolicyWindow(integer $current_epoch, integer $previous_epoch, null $previous_punch_status)





* Visibility: **public**


#### Arguments
* $current_epoch **integer** - EPOCH
* $previous_epoch **integer** - EPOCH
* $previous_punch_status **null**



### getDefaultPunchSettings

    array PunchFactory::getDefaultPunchSettings(object $user_obj, integer $epoch, object $station_obj, object $permission_obj)





* Visibility: **public**


#### Arguments
* $user_obj **object**
* $epoch **integer** - EPOCH
* $station_obj **object**
* $permission_obj **object**



### getTainted

    boolean PunchFactory::getTainted()

Determine if the punch was manually created (without punching in/out) or modified by someone other than the person who punched in/out.

Allow for employees manually entering in their own punches (and editing) without that being marked as tainted.

* Visibility: **public**




### getHasImage

    boolean PunchFactory::getHasImage()





* Visibility: **public**




### setHasImage

    boolean PunchFactory::setHasImage($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### isImageExists

    boolean PunchFactory::isImageExists(string $company_id, string $user_id, string $punch_id)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $punch_id **string** - UUID



### saveImage

    boolean|integer PunchFactory::saveImage(string $company_id, string $user_id, string $punch_id)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $punch_id **string** - UUID



### getImageFileName

    boolean|string PunchFactory::getImageFileName(string $company_id, string $user_id, string $punch_id)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $punch_id **string** - UUID



### cleanStoragePath

    boolean PunchFactory::cleanStoragePath(string $company_id, string $user_id, string $punch_id)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $punch_id **string** - UUID



### getImage

    boolean|string PunchFactory::getImage(string $company_id, string $user_id, string $punch_id)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $punch_id **string** - UUID



### setImage

    boolean PunchFactory::setImage($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### Validate

    boolean PunchFactory::Validate(boolean $ignore_warning)





* Visibility: **public**


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean PunchFactory::preSave()





* Visibility: **public**




### postSave

    boolean PunchFactory::postSave()





* Visibility: **public**




### calcMealAndBreakTotalTime

    array|boolean PunchFactory::calcMealAndBreakTotalTime($data)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $data **mixed**



### setObjectFromArray

    boolean PunchFactory::setObjectFromArray($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### getObjectAsArray

    array PunchFactory::getObjectAsArray(null $include_columns, boolean $permission_children_ids)





* Visibility: **public**


#### Arguments
* $include_columns **null**
* $permission_children_ids **boolean**



### addLog

    boolean PunchFactory::addLog($log_action)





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



