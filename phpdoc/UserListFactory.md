UserListFactory
===============






* Class name: UserListFactory
* Namespace: 
* Parent class: [UserFactory](UserFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'users'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'users_id_seq'





* Visibility: **protected**


### $user_preference_obj

    protected mixed $user_preference_obj = NULL





* Visibility: **protected**


### $user_tax_obj

    protected mixed $user_tax_obj = NULL





* Visibility: **protected**


### $legal_entity_obj

    protected mixed $legal_entity_obj = NULL





* Visibility: **protected**


### $company_obj

    protected mixed $company_obj = NULL





* Visibility: **protected**


### $title_obj

    protected mixed $title_obj = NULL





* Visibility: **protected**


### $branch_obj

    protected mixed $branch_obj = NULL





* Visibility: **protected**


### $department_obj

    protected mixed $department_obj = NULL





* Visibility: **protected**


### $group_obj

    protected mixed $group_obj = NULL





* Visibility: **protected**


### $currency_obj

    protected mixed $currency_obj = NULL





* Visibility: **protected**


### $username_validator_regex

    public mixed $username_validator_regex = '/^[a-z0-9-_\.@\+]{1,250}$/i'





* Visibility: **public**


### $phoneid_validator_regex

    public mixed $phoneid_validator_regex = '/^[0-9]{1,250}$/i'





* Visibility: **public**


### $phonepassword_validator_regex

    protected mixed $phonepassword_validator_regex = '/^[0-9]{1,250}$/i'





* Visibility: **protected**


### $name_validator_regex

    protected mixed $name_validator_regex = '/^[a-zA-Z- \.\'()\[\]|\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $address_validator_regex

    protected mixed $address_validator_regex = '/^[a-zA-Z0-9-,_\/\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $city_validator_regex

    protected mixed $city_validator_regex = '/^[a-zA-Z0-9-,_\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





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

    \UserListFactory UserListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByStatus

    \UserListFactory UserListFactory::getByStatus($status, array $where, array $order)





* Visibility: **public**


#### Arguments
* $status **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getUniqueCountryByCompanyId

    boolean UserListFactory::getUniqueCountryByCompanyId(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndStatus

    \UserListFactory UserListFactory::getByCompanyIdAndStatus(string $company_id, $status, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $status **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getFullNameById

    boolean UserListFactory::getFullNameById(string $id)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $id **string** - UUID



### getById

    boolean|\UserListFactory UserListFactory::getById(string $id)





* Visibility: **public**


#### Arguments
* $id **string** - UUID



### getByIdAndCompanyId

    boolean|\UserListFactory UserListFactory::getByIdAndCompanyId(string $id, string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByLegalEntityIdAndCompanyId

    boolean|\UserListFactory UserListFactory::getByLegalEntityIdAndCompanyId(string $id, string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getCompanyValidUserIds

    boolean UserListFactory::getCompanyValidUserIds(string $id, string $company_id)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID



### getByUserName

    boolean|\UserListFactory UserListFactory::getByUserName($user_name, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_name **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByHomeEmailOrWorkEmail

    boolean|\UserListFactory UserListFactory::getByHomeEmailOrWorkEmail($email)





* Visibility: **public**


#### Arguments
* $email **mixed**



### getByEmailIsValidKey

    boolean|\UserListFactory UserListFactory::getByEmailIsValidKey($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### getByPasswordResetKey

    boolean|\UserListFactory UserListFactory::getByPasswordResetKey($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### getByUserNameAndCompanyId

    boolean|\UserListFactory UserListFactory::getByUserNameAndCompanyId($user_name, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_name **mixed**
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserNameAndStatus

    boolean|\UserListFactory UserListFactory::getByUserNameAndStatus($user_name, $status, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_name **mixed**
* $status **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPhoneIdAndStatus

    boolean|\UserListFactory UserListFactory::getByPhoneIdAndStatus(string $phone_id, $status, array $where, array $order)





* Visibility: **public**


#### Arguments
* $phone_id **string** - UUID
* $status **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndStatus

    boolean|\UserListFactory UserListFactory::getByIdAndStatus(string $id, $status, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $status **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCurrencyID

    boolean|\UserListFactory UserListFactory::getByCurrencyID(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndPermissionLevel

    boolean|\UserListFactory UserListFactory::getByCompanyIDAndPermissionLevel(string $company_id, $level, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $level **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndGroupID

    boolean|\UserListFactory UserListFactory::getByCompanyIDAndGroupID(string $company_id, string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndEmployeeNumber

    boolean|\UserListFactory UserListFactory::getByCompanyIDAndEmployeeNumber(string $company_id, $employee_number, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $employee_number **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndStationIDAndStatusAndDate

    boolean|\UserListFactory UserListFactory::getByCompanyIDAndStationIDAndStatusAndDate(string $company_id, string $station_id, integer $status_id, integer $date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $station_id **string** - UUID
* $status_id **integer**
* $date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndStationIDAndStatusAndDateAndValidUserIDs

    boolean|\UserListFactory UserListFactory::getByCompanyIDAndStationIDAndStatusAndDateAndValidUserIDs(string $company_id, string $station_id, integer $status_id, integer $date, array $valid_user_ids, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $station_id **string** - UUID
* $status_id **integer**
* $date **integer** - EPOCH
* $valid_user_ids **array**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndStationIDAndStatusAndEmployeeNumber

    boolean|\UserListFactory UserListFactory::getByCompanyIDAndStationIDAndStatusAndEmployeeNumber(string $company_id, string $station_id, integer $status_id, $employee_number, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $station_id **string** - UUID
* $status_id **integer**
* $employee_number **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\UserListFactory UserListFactory::getByCompanyId(string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndLongitudeAndLatitude

    boolean|\UserListFactory UserListFactory::getByCompanyIdAndLongitudeAndLatitude(string $company_id, $longitude, $latitude, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $longitude **mixed**
* $latitude **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdArray

    boolean UserListFactory::getByCompanyIdArray(string $company_id, boolean $include_blank, boolean $include_disabled, boolean $last_name_first)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $company_id **string** - UUID
* $include_blank **boolean**
* $include_disabled **boolean**
* $last_name_first **boolean**



### getArrayByListFactory

    boolean UserListFactory::getArrayByListFactory($lf, boolean $include_blank, boolean $include_disabled)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $lf **mixed**
* $include_blank **boolean**
* $include_disabled **boolean**



### getDeletedByCompanyIdAndDate

    boolean|\UserListFactory UserListFactory::getDeletedByCompanyIdAndDate(string $company_id, integer $date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getIsModifiedByCompanyIdAndDate

    boolean UserListFactory::getIsModifiedByCompanyIdAndDate(string $company_id, integer $date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getHighestEmployeeNumberByCompanyId

    boolean|\UserListFactory UserListFactory::getHighestEmployeeNumberByCompanyId(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getReportByCompanyIdAndUserIDList

    boolean|\UserListFactory UserListFactory::getReportByCompanyIdAndUserIDList(string $company_id, string $user_ids, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_ids **string** - UUID
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPIEmailAddressDataByArrayCriteria

    \UserListFactory UserListFactory::getAPIEmailAddressDataByArrayCriteria(null $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $filter_data **null**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|object UserListFactory::getAPISearchByCompanyIdAndArrayCriteria(integer $company_id, array $filter_data, integer $limit, integer $page, array $where, array $order, boolean $include_last_punch_time)

Return user records based on advanced filter criteria.



* Visibility: **public**


#### Arguments
* $company_id **integer** - Company ID
* $filter_data **array** - Filter criteria in array(&#039;id&#039; =&gt; array(1, 2), &#039;last_name&#039; =&gt; &#039;smith&#039; ) format, with possible top level array keys as follows: id, exclude_id, status_id, user_group_id, default_branch_id, default_department_id, title_id, currency_id, permission_control_id, pay_period_schedule_id, policy_group_id, sex_id, first_name, last_name, home_phone, work_phone, country, province, city, address1, address2, postal_code, employee_number, user_name, sin, work_email, home_email, tag, last_login_date, created_by, created_date, updated_by, updated_date
* $limit **integer** - Optional. Restrict the number of records returned
* $page **integer** - Optional. Specify the page of records to return
* $where **array** - Optional. Additional WHERE clauses in array( &#039;column&#039; =&gt; &#039;value&#039;, &#039;column&#039; =&gt; &#039;value&#039; ) format.
* $order **array** - Optional. Sort order in array( &#039;column&#039; =&gt; ASC, &#039;column2&#039; =&gt; DESC ) format.
* $include_last_punch_time **boolean**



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



### getUserPreferenceObject

    boolean|null|object UserFactory::getUserPreferenceObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getCompanyObject

    boolean UserFactory::getCompanyObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getLegalEntityObject

    boolean UserFactory::getLegalEntityObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getTitleObject

    boolean UserFactory::getTitleObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getDefaultBranchObject

    boolean UserFactory::getDefaultBranchObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getDefaultDepartmentObject

    boolean UserFactory::getDefaultDepartmentObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getGroupObject

    boolean UserFactory::getGroupObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getCurrencyObject

    boolean UserFactory::getCurrencyObject()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getCompany

    boolean|integer|string UserFactory::getCompany()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setCompany

    boolean UserFactory::setCompany(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getLegalEntity

    boolean|mixed UserFactory::getLegalEntity()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setLegalEntity

    boolean UserFactory::setLegalEntity(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getStatus

    boolean|integer UserFactory::getStatus()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setStatus

    boolean UserFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getGroup

    boolean|mixed UserFactory::getGroup()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setGroup

    boolean UserFactory::setGroup(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getPermissionLevel

    boolean|integer UserFactory::getPermissionLevel()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getCurrentUserPermissionLevel

    boolean|integer UserFactory::getCurrentUserPermissionLevel()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getPermissionControl

    boolean UserFactory::getPermissionControl($force)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $force **mixed**



### setPermissionControl

    boolean UserFactory::setPermissionControl(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getPayPeriodSchedule

    boolean UserFactory::getPayPeriodSchedule()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPayPeriodSchedule

    boolean UserFactory::setPayPeriodSchedule(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getPolicyGroup

    boolean UserFactory::getPolicyGroup()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPolicyGroup

    boolean UserFactory::setPolicyGroup(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getHierarchyLevelDisplay

    boolean|string UserFactory::getHierarchyLevelDisplay()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getHierarchyControlDisplay

    boolean|string UserFactory::getHierarchyControlDisplay()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getHierarchyControl

    boolean UserFactory::getHierarchyControl()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setHierarchyControl

    boolean UserFactory::setHierarchyControl($data)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $data **mixed**



### getFeedbackRating

    boolean UserFactory::getFeedbackRating()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setFeedbackRating

    boolean UserFactory::setFeedbackRating($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getPromptForFeedback

    array|boolean UserFactory::getPromptForFeedback()

Determines if the user should be prompted for feedback.



* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### isUniqueUserName

    boolean UserFactory::isUniqueUserName($user_name)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $user_name **mixed**



### getUserName

    boolean|mixed UserFactory::getUserName()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setUserName

    boolean UserFactory::setUserName($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### checkPassword

    boolean UserFactory::checkPassword($password, boolean $check_password_policy)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $password **mixed**
* $check_password_policy **boolean**



### getPassword

    boolean|mixed UserFactory::getPassword()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPassword

    boolean UserFactory::setPassword($password, null $password_confirm, boolean $force)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $password **mixed**
* $password_confirm **null**
* $force **boolean**



### isPasswordPolicyEnabled

    boolean UserFactory::isPasswordPolicyEnabled()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### isFirstLogin

    boolean UserFactory::isFirstLogin()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### isCompromisedPassword

    boolean UserFactory::isCompromisedPassword()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### checkPasswordAge

    boolean UserFactory::checkPasswordAge()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getPasswordUpdatedDate

    boolean|mixed UserFactory::getPasswordUpdatedDate()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPasswordUpdatedDate

    boolean UserFactory::setPasswordUpdatedDate(integer $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **integer** - EPOCH



### isUniquePhoneId

    boolean UserFactory::isUniquePhoneId(string $phone_id)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $phone_id **string** - UUID



### getPhoneId

    boolean|string UserFactory::getPhoneId()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPhoneId

    boolean UserFactory::setPhoneId(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### checkPhonePassword

    boolean UserFactory::checkPhonePassword($password)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $password **mixed**



### getPhonePassword

    boolean|mixed UserFactory::getPhonePassword()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPhonePassword

    boolean UserFactory::setPhonePassword($phone_password, boolean $force)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $phone_password **mixed**
* $force **boolean**



### getNextAvailableEmployeeNumber

    integer|null UserFactory::getNextAvailableEmployeeNumber(string $company_id)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $company_id **string** - UUID



### isUniqueEmployeeNumber

    boolean UserFactory::isUniqueEmployeeNumber(string $id)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $id **string** - UUID



### checkEmployeeNumber

    boolean UserFactory::checkEmployeeNumber(string $id)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $id **string** - UUID



### getEmployeeNumber

    boolean|integer UserFactory::getEmployeeNumber()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setEmployeeNumber

    boolean UserFactory::setEmployeeNumber($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getTitle

    boolean|mixed UserFactory::getTitle()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setTitle

    boolean UserFactory::setTitle(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getEthnicGroup

    boolean UserFactory::getEthnicGroup()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setEthnicGroup

    boolean UserFactory::setEthnicGroup(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getDefaultJob

    boolean|mixed UserFactory::getDefaultJob()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setDefaultJob

    boolean UserFactory::setDefaultJob(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getDefaultJobItem

    boolean|mixed UserFactory::getDefaultJobItem()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setDefaultJobItem

    boolean UserFactory::setDefaultJobItem(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getDefaultBranch

    boolean|mixed UserFactory::getDefaultBranch()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setDefaultBranch

    boolean UserFactory::setDefaultBranch(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getDefaultDepartment

    boolean|mixed UserFactory::getDefaultDepartment()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setDefaultDepartment

    boolean UserFactory::setDefaultDepartment(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getFullName

    boolean|string UserFactory::getFullName(boolean $reverse, boolean $include_middle)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $reverse **boolean**
* $include_middle **boolean**



### getFirstName

    boolean|mixed UserFactory::getFirstName()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setFirstName

    boolean UserFactory::setFirstName($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getFirstNameMetaphone

    boolean|mixed UserFactory::getFirstNameMetaphone()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setFirstNameMetaphone

    boolean UserFactory::setFirstNameMetaphone($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getMiddleInitial

    boolean UserFactory::getMiddleInitial()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getMiddleName

    boolean|mixed UserFactory::getMiddleName()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setMiddleName

    boolean UserFactory::setMiddleName($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getLastName

    boolean|mixed UserFactory::getLastName()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setLastName

    boolean UserFactory::setLastName($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getLastNameMetaphone

    boolean|mixed UserFactory::getLastNameMetaphone()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setLastNameMetaphone

    boolean UserFactory::setLastNameMetaphone($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getSecondLastName

    boolean|mixed UserFactory::getSecondLastName()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setSecondLastName

    boolean UserFactory::setSecondLastName($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getSex

    boolean|integer UserFactory::getSex()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setSex

    boolean UserFactory::setSex($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getAddress1

    boolean UserFactory::getAddress1()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setAddress1

    boolean UserFactory::setAddress1($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getAddress2

    boolean UserFactory::getAddress2()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setAddress2

    boolean UserFactory::setAddress2($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getCity

    boolean|mixed UserFactory::getCity()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setCity

    boolean UserFactory::setCity($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getCountry

    boolean|mixed UserFactory::getCountry()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setCountry

    boolean UserFactory::setCountry($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getProvince

    boolean|mixed UserFactory::getProvince()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setProvince

    boolean UserFactory::setProvince($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getPostalCode

    boolean|mixed UserFactory::getPostalCode()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPostalCode

    boolean UserFactory::setPostalCode($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getLongitude

    boolean|float UserFactory::getLongitude()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setLongitude

    boolean UserFactory::setLongitude($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getLatitude

    boolean|float UserFactory::getLatitude()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setLatitude

    boolean UserFactory::setLatitude($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getWorkPhone

    boolean|mixed UserFactory::getWorkPhone()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setWorkPhone

    boolean UserFactory::setWorkPhone($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getWorkPhoneExt

    boolean|mixed UserFactory::getWorkPhoneExt()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setWorkPhoneExt

    boolean UserFactory::setWorkPhoneExt($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getHomePhone

    boolean|mixed UserFactory::getHomePhone()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setHomePhone

    boolean UserFactory::setHomePhone($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getMobilePhone

    boolean|mixed UserFactory::getMobilePhone()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setMobilePhone

    boolean UserFactory::setMobilePhone($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getFaxPhone

    boolean|mixed UserFactory::getFaxPhone()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setFaxPhone

    boolean UserFactory::setFaxPhone($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### isUniqueHomeEmail

    boolean UserFactory::isUniqueHomeEmail($email)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $email **mixed**



### getHomeEmail

    boolean|mixed UserFactory::getHomeEmail()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setHomeEmail

    boolean UserFactory::setHomeEmail($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getHomeEmailIsValid

    boolean UserFactory::getHomeEmailIsValid()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setHomeEmailIsValid

    boolean UserFactory::setHomeEmailIsValid($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getHomeEmailIsValidKey

    boolean|mixed UserFactory::getHomeEmailIsValidKey()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setHomeEmailIsValidKey

    boolean UserFactory::setHomeEmailIsValidKey($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getHomeEmailIsValidDate

    mixed UserFactory::getHomeEmailIsValidDate()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setHomeEmailIsValidDate

    boolean UserFactory::setHomeEmailIsValidDate(integer $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **integer** - EPOCH



### isUniqueWorkEmail

    boolean UserFactory::isUniqueWorkEmail($email)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $email **mixed**



### getWorkEmail

    boolean|mixed UserFactory::getWorkEmail()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setWorkEmail

    boolean UserFactory::setWorkEmail($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getWorkEmailIsValid

    boolean UserFactory::getWorkEmailIsValid()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setWorkEmailIsValid

    boolean UserFactory::setWorkEmailIsValid($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getWorkEmailIsValidKey

    boolean|mixed UserFactory::getWorkEmailIsValidKey()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setWorkEmailIsValidKey

    boolean UserFactory::setWorkEmailIsValidKey($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getWorkEmailIsValidDate

    mixed UserFactory::getWorkEmailIsValidDate()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setWorkEmailIsValidDate

    boolean UserFactory::setWorkEmailIsValidDate(integer $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **integer** - EPOCH



### getAge

    float UserFactory::getAge()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getBirthDate

    boolean|mixed UserFactory::getBirthDate($raw)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $raw **mixed**



### setBirthDate

    boolean UserFactory::setBirthDate(integer $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **integer** - EPOCH



### isValidWageForHireDate

    boolean UserFactory::isValidWageForHireDate(integer $epoch)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $epoch **integer** - EPOCH



### getHireDate

    boolean|mixed UserFactory::getHireDate($raw)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $raw **mixed**



### setHireDate

    boolean UserFactory::setHireDate($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getTerminationDate

    boolean|mixed UserFactory::getTerminationDate($raw)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $raw **mixed**



### setTerminationDate

    boolean UserFactory::setTerminationDate(integer $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **integer** - EPOCH



### getLastLoginDate

    boolean|mixed UserFactory::getLastLoginDate()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setLastLoginDate

    boolean UserFactory::setLastLoginDate(integer $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **integer** - EPOCH



### getCurrency

    boolean|mixed UserFactory::getCurrency()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setCurrency

    boolean UserFactory::setCurrency(string $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **string** - UUID



### getSecureSIN

    boolean|string UserFactory::getSecureSIN(null $sin)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $sin **null**



### getSIN

    boolean|mixed UserFactory::getSIN()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setSIN

    boolean UserFactory::setSIN($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### isUniqueSIN

    mixed UserFactory::isUniqueSIN($sin)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $sin **mixed**



### getOtherID1

    boolean UserFactory::getOtherID1()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setOtherID1

    boolean UserFactory::setOtherID1($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getOtherID2

    boolean UserFactory::getOtherID2()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setOtherID2

    boolean UserFactory::setOtherID2($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getOtherID3

    boolean UserFactory::getOtherID3()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setOtherID3

    boolean UserFactory::setOtherID3($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getOtherID4

    boolean UserFactory::getOtherID4()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setOtherID4

    boolean UserFactory::setOtherID4($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getOtherID5

    boolean UserFactory::getOtherID5()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setOtherID5

    boolean UserFactory::setOtherID5($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getNote

    boolean|mixed UserFactory::getNote()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setNote

    boolean UserFactory::setNote($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### sendValidateEmail

    boolean UserFactory::sendValidateEmail(string $type)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $type **string**



### encryptPasswordResetKey

    string UserFactory::encryptPasswordResetKey($key)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $key **mixed**



### checkPasswordResetKey

    boolean UserFactory::checkPasswordResetKey($key)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $key **mixed**



### sendPasswordResetEmail

    boolean UserFactory::sendPasswordResetEmail()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getPasswordResetKey

    boolean|mixed UserFactory::getPasswordResetKey()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPasswordResetKey

    boolean UserFactory::setPasswordResetKey($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### getPasswordResetDate

    mixed UserFactory::getPasswordResetDate()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setPasswordResetDate

    boolean UserFactory::setPasswordResetDate(integer $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **integer** - EPOCH



### setEnableClearPasswordResetData

    boolean UserFactory::setEnableClearPasswordResetData(boolean $value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **boolean**



### getEnableClearPasswordResetData

    boolean UserFactory::getEnableClearPasswordResetData()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### isPhotoExists

    boolean UserFactory::isPhotoExists()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getPhotoFileName

    boolean|string UserFactory::getPhotoFileName(string $company_id, string $user_id, boolean $include_default_photo)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $include_default_photo **boolean**



### cleanStoragePath

    boolean UserFactory::cleanStoragePath(string $company_id, string $user_id)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID



### getStoragePath

    boolean|string UserFactory::getStoragePath(string $company_id, string $user_id)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID



### getTag

    boolean|string UserFactory::getTag()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setTag

    boolean UserFactory::setTag($value)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $value **mixed**



### UnsubscribeEmail

    boolean UserFactory::UnsubscribeEmail($email)





* Visibility: **public**
* This method is **static**.
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $email **mixed**



### Validate

    boolean UserFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean UserFactory::preSave()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### postSave

    boolean UserFactory::postSave()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### getMapURL

    boolean|string UserFactory::getMapURL()





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)




### setObjectFromArray

    boolean UserFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array UserFactory::getObjectAsArray(null $include_columns, boolean $permission_children_ids)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


#### Arguments
* $include_columns **null**
* $permission_children_ids **boolean**



### addLog

    boolean UserFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [UserFactory](UserFactory)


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



