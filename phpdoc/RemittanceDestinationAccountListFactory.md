RemittanceDestinationAccountListFactory
===============






* Class name: RemittanceDestinationAccountListFactory
* Namespace: 
* Parent class: [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'remittance_destination_account'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'remittance_destination_account_id_seq'





* Visibility: **protected**


### $user_obj

    protected mixed $user_obj = NULL





* Visibility: **protected**


### $remittance_source_account_obj

    protected mixed $remittance_source_account_obj = NULL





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


### getAll

    \RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByRemittanceSourceAccountId

    boolean|\RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getByRemittanceSourceAccountId(string $id, integer $limit, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByRemittanceSourceAccountIdAndNotUserLegalEntityId

    boolean|\RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getByRemittanceSourceAccountIdAndNotUserLegalEntityId(string $id, string $legal_entity_id, integer $limit, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $legal_entity_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndStatusId

    boolean|\RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getByUserIdAndStatusId(string $user_id, integer $status_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $status_id **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndCompany

    \RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getByUserIdAndCompany(string $user_id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    boolean|\RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getByIdAndCompanyId(string $id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\RemittanceDestinationAccountListFactory RemittanceDestinationAccountListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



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



### getUserObject

    boolean RemittanceDestinationAccountFactory::getUserObject()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### getRemittanceSourceAccountObject

    boolean RemittanceDestinationAccountFactory::getRemittanceSourceAccountObject()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### getRemittanceSourceAccount

    boolean|mixed RemittanceDestinationAccountFactory::getRemittanceSourceAccount()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setRemittanceSourceAccount

    boolean RemittanceDestinationAccountFactory::setRemittanceSourceAccount(string $value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **string** - UUID



### getUser

    mixed RemittanceDestinationAccountFactory::getUser()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setUser

    boolean RemittanceDestinationAccountFactory::setUser(string $value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **string** - UUID



### getLegalEntity

    boolean RemittanceDestinationAccountFactory::getLegalEntity()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### getCurrency

    boolean|mixed RemittanceDestinationAccountFactory::getCurrency()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setCurrency

    boolean RemittanceDestinationAccountFactory::setCurrency(string $value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **string** - UUID



### getStatus

    boolean|integer RemittanceDestinationAccountFactory::getStatus()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setStatus

    boolean RemittanceDestinationAccountFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getType

    boolean|integer RemittanceDestinationAccountFactory::getType()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setType

    boolean RemittanceDestinationAccountFactory::setType($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### isUniqueName

    boolean RemittanceDestinationAccountFactory::isUniqueName($name)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $name **mixed**



### getName

    boolean|mixed RemittanceDestinationAccountFactory::getName()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setName

    boolean RemittanceDestinationAccountFactory::setName($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getDescription

    boolean|mixed RemittanceDestinationAccountFactory::getDescription()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setDescription

    boolean RemittanceDestinationAccountFactory::setDescription($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getAmountType

    boolean|integer RemittanceDestinationAccountFactory::getAmountType()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setAmountType

    boolean RemittanceDestinationAccountFactory::setAmountType(integer $value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **integer**



### getAmount

    boolean|string RemittanceDestinationAccountFactory::getAmount()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setAmount

    boolean RemittanceDestinationAccountFactory::setAmount($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getDisplayPercentAmount

    string RemittanceDestinationAccountFactory::getDisplayPercentAmount()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### getPercentAmount

    null RemittanceDestinationAccountFactory::getPercentAmount()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setPercentAmount

    boolean RemittanceDestinationAccountFactory::setPercentAmount($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getPriority

    boolean|mixed RemittanceDestinationAccountFactory::getPriority()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setPriority

    boolean RemittanceDestinationAccountFactory::setPriority($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue1

    boolean RemittanceDestinationAccountFactory::getValue1()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue1

    boolean RemittanceDestinationAccountFactory::setValue1($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue2

    boolean RemittanceDestinationAccountFactory::getValue2()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue2

    boolean RemittanceDestinationAccountFactory::setValue2($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getSecureValue3

    boolean|string RemittanceDestinationAccountFactory::getSecureValue3($account)

VALUE 3 is the account number. It must be stored encrypted.



* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $account **mixed**



### getValue3

    boolean RemittanceDestinationAccountFactory::getValue3($value)

VALUE 3 is the account number. It must be stored encrypted. Use getSecureAccountNumber()



* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### setValue3

    boolean RemittanceDestinationAccountFactory::setValue3($value)

VALUE 3 is the account number. It needs to be encrypted.



* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue4

    boolean RemittanceDestinationAccountFactory::getValue4()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue4

    boolean RemittanceDestinationAccountFactory::setValue4($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue5

    boolean RemittanceDestinationAccountFactory::getValue5()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue5

    boolean RemittanceDestinationAccountFactory::setValue5($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue6

    boolean RemittanceDestinationAccountFactory::getValue6()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue6

    boolean RemittanceDestinationAccountFactory::setValue6($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue7

    boolean RemittanceDestinationAccountFactory::getValue7()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue7

    boolean RemittanceDestinationAccountFactory::setValue7($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue8

    boolean RemittanceDestinationAccountFactory::getValue8()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue8

    boolean RemittanceDestinationAccountFactory::setValue8($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue9

    boolean RemittanceDestinationAccountFactory::getValue9()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue9

    boolean RemittanceDestinationAccountFactory::setValue9($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getValue10

    boolean RemittanceDestinationAccountFactory::getValue10()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setValue10

    boolean RemittanceDestinationAccountFactory::setValue10($value)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $value **mixed**



### getEnableBlankRemittanceSourceAccount

    boolean RemittanceDestinationAccountFactory::getEnableBlankRemittanceSourceAccount()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setEnableBlankRemittanceSourceAccount

    boolean RemittanceDestinationAccountFactory::setEnableBlankRemittanceSourceAccount($bool)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $bool **mixed**



### MigrateLegalEntity

    mixed RemittanceDestinationAccountFactory::MigrateLegalEntity($user_obj, $data_diff)

Migrates RemittanceDestinationAccount as best as it possibly can for an employee when switching legal entities.



* Visibility: **public**
* This method is **static**.
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $user_obj **mixed** - object
* $data_diff **mixed** - array



### Validate

    boolean RemittanceDestinationAccountFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean RemittanceDestinationAccountFactory::preSave()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### postSave

    boolean RemittanceDestinationAccountFactory::postSave()





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)




### setObjectFromArray

    boolean RemittanceDestinationAccountFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    mixed RemittanceDestinationAccountFactory::getObjectAsArray(null $include_columns, $permission_children_ids)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


#### Arguments
* $include_columns **null**
* $permission_children_ids **mixed**



### addLog

    boolean RemittanceDestinationAccountFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [RemittanceDestinationAccountFactory](RemittanceDestinationAccountFactory)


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



