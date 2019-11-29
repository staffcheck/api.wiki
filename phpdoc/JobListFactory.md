JobListFactory
===============






* Class name: JobListFactory
* Namespace: 
* Parent class: [JobFactory](JobFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'job'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'job_id_seq'





* Visibility: **protected**


### $address_validator_regex

    protected mixed $address_validator_regex = '/^[a-zA-Z0-9-,_\/\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $city_validator_regex

    protected mixed $city_validator_regex = '/^[a-zA-Z0-9-,_\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $company_obj

    protected mixed $company_obj = NULL





* Visibility: **protected**


### $client_obj

    protected mixed $client_obj = NULL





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

    \JobListFactory JobListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\JobListFactory JobListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByManualIdAndCompanyId

    boolean|\JobListFactory JobListFactory::getByManualIdAndCompanyId(string $id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdList

    boolean|\JobListFactory JobListFactory::getByIdList(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndUserIdAndStatus

    boolean|\JobListFactory JobListFactory::getByIdAndUserIdAndStatus(string $id, string $user_id, integer $status_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $user_id **string** - UUID
* $status_id **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndStatusAndDate

    boolean|\JobListFactory JobListFactory::getByCompanyIDAndStatusAndDate(string $company_id, integer $status_id, integer $date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $status_id **integer**
* $date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndStatusAndDateAndValidIDs

    boolean|\JobListFactory JobListFactory::getByCompanyIDAndStatusAndDateAndValidIDs(string $company_id, integer $status_id, integer $date, array $valid_ids, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $status_id **integer**
* $date **integer** - EPOCH
* $valid_ids **array**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getHighestManualIDByCompanyId

    boolean|\JobListFactory JobListFactory::getHighestManualIDByCompanyId(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\JobListFactory JobListFactory::getByCompanyId(string $id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdArray

    array|boolean JobListFactory::getByCompanyIdArray(string $company_id, boolean $include_blank)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $company_id **string** - UUID
* $include_blank **boolean**



### getArrayByListFactory

    array|boolean JobListFactory::getArrayByListFactory($lf, boolean $include_blank, boolean $include_disabled)





* Visibility: **public**


#### Arguments
* $lf **mixed**
* $include_blank **boolean**
* $include_disabled **boolean**



### getManualIDArrayByListFactory

    array|boolean JobListFactory::getManualIDArrayByListFactory($lf, boolean $include_disabled)





* Visibility: **public**


#### Arguments
* $lf **mixed**
* $include_disabled **boolean**



### getByCompanyIdAndIdAndUserId

    boolean|\JobListFactory JobListFactory::getByCompanyIdAndIdAndUserId(string $company_id, string $id, string $user_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID
* $user_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getJobToUserMapByCompanyIdAndStatus

    boolean JobListFactory::getJobToUserMapByCompanyIdAndStatus(string $company_id, integer $status_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $status_id **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndUserIdAndStatus

    boolean|\JobListFactory JobListFactory::getByCompanyIdAndUserIdAndStatus(string $company_id, string $user_id, integer $status_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $status_id **integer**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndUserIdAndStatusArray

    array|boolean JobListFactory::getByCompanyIdAndUserIdAndStatusArray(string $company_id, string $user_id, integer $status_id, boolean $include_blank)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $status_id **integer**
* $include_blank **boolean**



### getByIdAndCompanyId

    boolean|\JobListFactory JobListFactory::getByIdAndCompanyId(string $id, string $company_id, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByStatusIdAndCompanyId

    boolean|\JobListFactory JobListFactory::getByStatusIdAndCompanyId(integer $status_id, string $company_id, array $order)





* Visibility: **public**


#### Arguments
* $status_id **integer**
* $company_id **string** - UUID
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndStatusArray

    array|boolean JobListFactory::getByCompanyIdAndStatusArray(string $company_id, integer $status_id, boolean $include_blank)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $status_id **integer**
* $include_blank **boolean**



### getByCompanyIdAndGroupId

    boolean|\JobListFactory JobListFactory::getByCompanyIdAndGroupId(string $company_id, string $group_id, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $group_id **string** - UUID
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndClientId

    boolean|\JobListFactory JobListFactory::getByCompanyIdAndClientId(string $id, string $client_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $client_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndLongitudeAndLatitude

    boolean|\JobListFactory JobListFactory::getByCompanyIdAndLongitudeAndLatitude(string $company_id, $longitude, $latitude, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $longitude **mixed**
* $latitude **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getIsModifiedByCompanyIdAndDate

    boolean JobListFactory::getIsModifiedByCompanyIdAndDate(string $company_id, integer $date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\JobListFactory JobListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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



### getCompanyObject

    null JobFactory::getCompanyObject()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### getCompany

    boolean|mixed JobFactory::getCompany()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setCompany

    boolean JobFactory::setCompany(string $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **string** - UUID



### getClientObject

    boolean|null JobFactory::getClientObject()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### getClient

    boolean|mixed JobFactory::getClient()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setClient

    boolean JobFactory::setClient(string $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **string** - UUID



### getStatus

    boolean|integer JobFactory::getStatus()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setStatus

    boolean JobFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getGroup

    boolean|mixed JobFactory::getGroup()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setGroup

    boolean JobFactory::setGroup(string $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **string** - UUID



### getBranch

    boolean|mixed JobFactory::getBranch()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setBranch

    boolean JobFactory::setBranch(string $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **string** - UUID



### getDepartment

    boolean|mixed JobFactory::getDepartment()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setDepartment

    boolean JobFactory::setDepartment(string $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **string** - UUID



### getAddress1

    boolean JobFactory::getAddress1()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setAddress1

    boolean JobFactory::setAddress1($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getAddress2

    boolean JobFactory::getAddress2()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setAddress2

    boolean JobFactory::setAddress2($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getCity

    boolean|mixed JobFactory::getCity()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setCity

    boolean JobFactory::setCity($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getProvince

    boolean|mixed JobFactory::getProvince()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setProvince

    boolean JobFactory::setProvince($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getCountry

    boolean|mixed JobFactory::getCountry()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setCountry

    boolean JobFactory::setCountry($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getPostalCode

    boolean|mixed JobFactory::getPostalCode()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setPostalCode

    boolean JobFactory::setPostalCode($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getLongitude

    boolean|float JobFactory::getLongitude()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setLongitude

    boolean JobFactory::setLongitude($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getLatitude

    boolean|float JobFactory::getLatitude()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setLatitude

    boolean JobFactory::setLatitude($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getSupervisor

    boolean|mixed JobFactory::getSupervisor()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setSupervisor

    boolean JobFactory::setSupervisor(string $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **string** - UUID



### getOtherID1

    boolean JobFactory::getOtherID1()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setOtherID1

    boolean JobFactory::setOtherID1($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getOtherID2

    boolean JobFactory::getOtherID2()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setOtherID2

    boolean JobFactory::setOtherID2($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getOtherID3

    boolean JobFactory::getOtherID3()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setOtherID3

    boolean JobFactory::setOtherID3($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getOtherID4

    boolean JobFactory::getOtherID4()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setOtherID4

    boolean JobFactory::setOtherID4($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getOtherID5

    boolean JobFactory::getOtherID5()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setOtherID5

    boolean JobFactory::setOtherID5($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getIButtonID

    integer JobFactory::getIButtonID()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setIButtonID

    boolean JobFactory::setIButtonID($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### isUniqueManualID

    boolean JobFactory::isUniqueManualID(string $id)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $id **string** - UUID



### getNextAvailableManualId

    integer JobFactory::getNextAvailableManualId(string $company_id)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $company_id **string** - UUID



### getManualID

    boolean|integer JobFactory::getManualID()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setManualID

    boolean JobFactory::setManualID($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getName

    boolean|mixed JobFactory::getName()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setName

    boolean JobFactory::setName($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getNameMetaphone

    boolean|mixed JobFactory::getNameMetaphone()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setNameMetaphone

    boolean JobFactory::setNameMetaphone($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getDescription

    boolean|mixed JobFactory::getDescription()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setDescription

    boolean JobFactory::setDescription($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getSchedulePercent

    boolean|float|integer|null JobFactory::getSchedulePercent(boolean $epoch)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $epoch **boolean**



### getStartDate

    boolean|mixed JobFactory::getStartDate()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setStartDate

    boolean JobFactory::setStartDate(integer $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **integer** - EPOCH



### getEndDate

    boolean|mixed JobFactory::getEndDate()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setEndDate

    boolean JobFactory::setEndDate(integer $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **integer** - EPOCH



### getDefaultItem

    boolean|mixed JobFactory::getDefaultItem()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setDefaultItem

    boolean JobFactory::setDefaultItem(string $value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **string** - UUID



### getSerialPattern

    mixed JobFactory::getSerialPattern()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setSerialPattern

    boolean JobFactory::setSerialPattern($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getEstimateTime

    boolean|mixed JobFactory::getEstimateTime()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setEstimateTime

    boolean JobFactory::setEstimateTime($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getEstimateQuantity

    boolean|mixed JobFactory::getEstimateQuantity()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setEstimateQuantity

    boolean JobFactory::setEstimateQuantity($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getEstimateBadQuantity

    boolean|mixed JobFactory::getEstimateBadQuantity()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setEstimateBadQuantity

    boolean JobFactory::setEstimateBadQuantity($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getBadQuantityRate

    boolean|mixed JobFactory::getBadQuantityRate()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setBadQuantityRate

    boolean JobFactory::setBadQuantityRate($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getBillableRate

    boolean|mixed JobFactory::getBillableRate()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setBillableRate

    boolean JobFactory::setBillableRate($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getMinimumTime

    boolean|mixed JobFactory::getMinimumTime()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setMinimumTime

    boolean JobFactory::setMinimumTime($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getNote

    boolean|mixed JobFactory::getNote()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setNote

    boolean JobFactory::setNote($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getLocationNote

    boolean|mixed JobFactory::getLocationNote()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setLocationNote

    boolean JobFactory::setLocationNote($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getGEOFenceIds

    array|boolean JobFactory::getGEOFenceIds()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setGEOFenceIds

    boolean JobFactory::setGEOFenceIds(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getTag

    boolean|string JobFactory::getTag()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setTag

    boolean JobFactory::setTag($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### isAllowedUser

    boolean JobFactory::isAllowedUser(string $id)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $id **string** - UUID



### isAllowedItem

    boolean JobFactory::isAllowedItem(string $id)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $id **string** - UUID



### getUserGroupSelectionType

    boolean|integer JobFactory::getUserGroupSelectionType()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setUserGroupSelectionType

    boolean JobFactory::setUserGroupSelectionType($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getUserGroup

    array|boolean JobFactory::getUserGroup()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setUserGroup

    boolean JobFactory::setUserGroup(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getUserBranchSelectionType

    boolean|integer JobFactory::getUserBranchSelectionType()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setUserBranchSelectionType

    boolean JobFactory::setUserBranchSelectionType($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getUserBranch

    array|boolean JobFactory::getUserBranch()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setUserBranch

    boolean JobFactory::setUserBranch(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getUserDepartmentSelectionType

    boolean|integer JobFactory::getUserDepartmentSelectionType()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setUserDepartmentSelectionType

    boolean JobFactory::setUserDepartmentSelectionType($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getUserDepartment

    array|boolean JobFactory::getUserDepartment()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setUserDepartment

    boolean JobFactory::setUserDepartment(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getIncludeUser

    array|boolean JobFactory::getIncludeUser()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setIncludeUser

    boolean JobFactory::setIncludeUser(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getExcludeUser

    array|boolean JobFactory::getExcludeUser()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setExcludeUser

    boolean JobFactory::setExcludeUser(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getJobItemGroupSelectionType

    boolean|integer JobFactory::getJobItemGroupSelectionType()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setJobItemGroupSelectionType

    boolean JobFactory::setJobItemGroupSelectionType($value)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $value **mixed**



### getJobItemGroup

    array|boolean JobFactory::getJobItemGroup()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setJobItemGroup

    boolean JobFactory::setJobItemGroup(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getIncludeJobItem

    array|boolean JobFactory::getIncludeJobItem()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setIncludeJobItem

    boolean JobFactory::setIncludeJobItem(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### getExcludeJobItem

    array|boolean JobFactory::getExcludeJobItem()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setExcludeJobItem

    boolean JobFactory::setExcludeJobItem(string $ids)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ids **string** - UUID



### createTransactions

    array|boolean JobFactory::createTransactions(integer $effective_date, integer $start_date, integer $end_date, array $flags)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $effective_date **integer** - EPOCH
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $flags **array**



### getEnableValidateDefaultItem

    boolean JobFactory::getEnableValidateDefaultItem()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setEnableValidateDefaultItem

    boolean JobFactory::setEnableValidateDefaultItem($bool)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $bool **mixed**



### Validate

    boolean JobFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean JobFactory::preSave()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### postSave

    boolean JobFactory::postSave()





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)




### setObjectFromArray

    boolean JobFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array JobFactory::getObjectAsArray(null $include_columns)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


#### Arguments
* $include_columns **null**



### addLog

    boolean JobFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [JobFactory](JobFactory)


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



