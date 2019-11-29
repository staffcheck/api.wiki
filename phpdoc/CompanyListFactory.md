CompanyListFactory
===============






* Class name: CompanyListFactory
* Namespace: 
* Parent class: [CompanyFactory](CompanyFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'company'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'company_id_seq'





* Visibility: **protected**


### $address_validator_regex

    protected mixed $address_validator_regex = '/^[a-zA-Z0-9-,_\/\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $city_validator_regex

    protected mixed $city_validator_regex = '/^[a-zA-Z0-9-,_\.\'#\ |\x{0080}-\x{FFFF}]{1,250}$/iu'





* Visibility: **protected**


### $short_name_validator_regex

    protected mixed $short_name_validator_regex = '/^[a-zA-Z0-9-]{1,15}$/iu'





* Visibility: **protected**


### $legal_entity_id

    public mixed $legal_entity_id = NULL





* Visibility: **public**


### $user_default_obj

    public mixed $user_default_obj = NULL





* Visibility: **public**


### $user_obj

    public mixed $user_obj = NULL





* Visibility: **public**


### $base_currency_obj

    public mixed $base_currency_obj = NULL





* Visibility: **public**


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

    \CompanyListFactory CompanyListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAllAndLastLoginDate

    \CompanyListFactory CompanyListFactory::getAllAndLastLoginDate(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAllByInValidContacts

    \CompanyListFactory CompanyListFactory::getAllByInValidContacts(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\CompanyListFactory CompanyListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\CompanyListFactory CompanyListFactory::getByCompanyId(string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    boolean|\CompanyListFactory CompanyListFactory::getByIdAndCompanyId(string $id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByStatusID

    boolean|\CompanyListFactory CompanyListFactory::getByStatusID(integer $status_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $status_id **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByShortNameAndStatus

    boolean|\CompanyListFactory CompanyListFactory::getByShortNameAndStatus($short_name, $status_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $short_name **mixed**
* $status_id **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserName

    boolean|\CompanyListFactory CompanyListFactory::getByUserName($user_name, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_name **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPhoneID

    boolean|\CompanyListFactory CompanyListFactory::getByPhoneID(string $phone_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $phone_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getArrayByListFactory

    array|boolean CompanyListFactory::getArrayByListFactory($lf, boolean $include_blank, boolean $include_disabled)





* Visibility: **public**


#### Arguments
* $lf **mixed**
* $include_blank **boolean**
* $include_disabled **boolean**



### getAllArray

    array CompanyListFactory::getAllArray()





* Visibility: **public**
* This method is **static**.




### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\CompanyListFactory CompanyListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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



### getUserDefaultObject

    boolean|null CompanyFactory::getUserDefaultObject()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### getUserObject

    boolean CompanyFactory::getUserObject(string $user_id)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $user_id **string** - UUID



### getTotalCurrencies

    mixed CompanyFactory::getTotalCurrencies()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### getBaseCurrencyObject

    boolean|null CompanyFactory::getBaseCurrencyObject()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### getParent

    boolean|mixed CompanyFactory::getParent()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setParent

    boolean CompanyFactory::setParent($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getStatus

    integer CompanyFactory::getStatus()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setStatus

    boolean CompanyFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getProductEdition

    boolean|integer CompanyFactory::getProductEdition()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setProductEdition

    boolean CompanyFactory::setProductEdition($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getName

    boolean|mixed CompanyFactory::getName()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setName

    boolean CompanyFactory::setName($name, boolean $force)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $name **mixed**
* $force **boolean**



### getNameMetaphone

    boolean|mixed CompanyFactory::getNameMetaphone()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setNameMetaphone

    boolean CompanyFactory::setNameMetaphone($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getIndustry

    integer CompanyFactory::getIndustry()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setIndustry

    boolean CompanyFactory::setIndustry($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getBusinessNumber

    boolean|mixed CompanyFactory::getBusinessNumber()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setBusinessNumber

    boolean CompanyFactory::setBusinessNumber($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getOriginatorID

    string CompanyFactory::getOriginatorID()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setOriginatorID

    boolean CompanyFactory::setOriginatorID($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getDataCenterID

    string CompanyFactory::getDataCenterID()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setDataCenterID

    string CompanyFactory::setDataCenterID($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getShortName

    boolean|mixed CompanyFactory::getShortName()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setShortName

    boolean CompanyFactory::setShortName($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getAddress1

    boolean|mixed CompanyFactory::getAddress1()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setAddress1

    boolean CompanyFactory::setAddress1($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getAddress2

    boolean|mixed CompanyFactory::getAddress2()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setAddress2

    boolean CompanyFactory::setAddress2($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getCity

    boolean|mixed CompanyFactory::getCity()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setCity

    boolean CompanyFactory::setCity($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getCountry

    boolean|mixed CompanyFactory::getCountry()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setCountry

    boolean CompanyFactory::setCountry($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getProvince

    boolean|mixed CompanyFactory::getProvince()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setProvince

    boolean CompanyFactory::setProvince($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getPostalCode

    boolean|mixed CompanyFactory::getPostalCode()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setPostalCode

    boolean CompanyFactory::setPostalCode($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLongitude

    boolean|float CompanyFactory::getLongitude()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLongitude

    boolean CompanyFactory::setLongitude($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLatitude

    boolean|float CompanyFactory::getLatitude()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLatitude

    boolean CompanyFactory::setLatitude($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getWorkPhone

    boolean|mixed CompanyFactory::getWorkPhone()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setWorkPhone

    boolean CompanyFactory::setWorkPhone($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getFaxPhone

    boolean|mixed CompanyFactory::getFaxPhone()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setFaxPhone

    boolean CompanyFactory::setFaxPhone($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getAdminContact

    boolean|mixed CompanyFactory::getAdminContact()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setAdminContact

    boolean CompanyFactory::setAdminContact($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getBillingContact

    boolean|mixed CompanyFactory::getBillingContact()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setBillingContact

    boolean CompanyFactory::setBillingContact($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getSupportContact

    boolean|mixed CompanyFactory::getSupportContact()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setSupportContact

    boolean CompanyFactory::setSupportContact($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getOtherID1

    boolean|mixed CompanyFactory::getOtherID1()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setOtherID1

    boolean CompanyFactory::setOtherID1($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getOtherID2

    boolean|mixed CompanyFactory::getOtherID2()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setOtherID2

    boolean CompanyFactory::setOtherID2($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getOtherID3

    boolean|mixed CompanyFactory::getOtherID3()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setOtherID3

    boolean CompanyFactory::setOtherID3($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getOtherID4

    boolean|mixed CompanyFactory::getOtherID4()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setOtherID4

    boolean CompanyFactory::setOtherID4($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getOtherID5

    boolean|mixed CompanyFactory::getOtherID5()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setOtherID5

    boolean CompanyFactory::setOtherID5($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getDefaultCurrency

    boolean CompanyFactory::getDefaultCurrency()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### getEnableAddLegalEntity

    boolean CompanyFactory::getEnableAddLegalEntity()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddLegalEntity

    boolean CompanyFactory::setEnableAddLegalEntity($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### getEnableAddCurrency

    boolean CompanyFactory::getEnableAddCurrency()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddCurrency

    boolean CompanyFactory::setEnableAddCurrency($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### getEnableAddPermissionGroupPreset

    boolean CompanyFactory::getEnableAddPermissionGroupPreset()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddPermissionGroupPreset

    boolean CompanyFactory::setEnableAddPermissionGroupPreset($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### getEnableAddStation

    boolean CompanyFactory::getEnableAddStation()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddStation

    boolean CompanyFactory::setEnableAddStation($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### getEnableAddPayStubEntryAccountPreset

    boolean CompanyFactory::getEnableAddPayStubEntryAccountPreset()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddPayStubEntryAccountPreset

    boolean CompanyFactory::setEnableAddPayStubEntryAccountPreset($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### getEnableAddCompanyDeductionPreset

    boolean CompanyFactory::getEnableAddCompanyDeductionPreset()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddCompanyDeductionPreset

    boolean CompanyFactory::setEnableAddCompanyDeductionPreset($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### getEnableAddUserDefaultPreset

    boolean CompanyFactory::getEnableAddUserDefaultPreset()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddUserDefaultPreset

    boolean CompanyFactory::setEnableAddUserDefaultPreset($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### getEnableSecondLastName

    boolean|mixed CompanyFactory::getEnableSecondLastName()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableSecondLastName

    boolean CompanyFactory::setEnableSecondLastName($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getMigrateURL

    boolean|mixed CompanyFactory::getMigrateURL()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setMigrateURL

    boolean CompanyFactory::setMigrateURL($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getSetupComplete

    boolean|mixed CompanyFactory::getSetupComplete()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setSetupComplete

    boolean CompanyFactory::setSetupComplete($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getEnableAddRecurringHolidayPreset

    boolean CompanyFactory::getEnableAddRecurringHolidayPreset()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setEnableAddRecurringHolidayPreset

    boolean CompanyFactory::setEnableAddRecurringHolidayPreset($bool)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $bool **mixed**



### isLogoExists

    boolean CompanyFactory::isLogoExists()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### getLogoFileName

    boolean|string CompanyFactory::getLogoFileName(string $company_id, boolean $include_default_logo, boolean $primary_company_logo, string $size)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $company_id **string** - UUID
* $include_default_logo **boolean**
* $primary_company_logo **boolean**
* $size **string**



### cleanStoragePath

    boolean CompanyFactory::cleanStoragePath(string $company_id)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $company_id **string** - UUID



### getStoragePath

    boolean|string CompanyFactory::getStoragePath(string $company_id)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $company_id **string** - UUID



### remoteSave

    boolean CompanyFactory::remoteSave()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### getPasswordPolicyType

    integer CompanyFactory::getPasswordPolicyType()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setPasswordPolicyType

    boolean CompanyFactory::setPasswordPolicyType($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getPasswordMinimumPermissionLevel

    boolean|mixed CompanyFactory::getPasswordMinimumPermissionLevel()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setPasswordMinimumPermissionLevel

    boolean CompanyFactory::setPasswordMinimumPermissionLevel($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getPasswordMinimumStrength

    boolean|mixed CompanyFactory::getPasswordMinimumStrength()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setPasswordMinimumStrength

    boolean CompanyFactory::setPasswordMinimumStrength($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getPasswordMinimumLength

    boolean|mixed CompanyFactory::getPasswordMinimumLength()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setPasswordMinimumLength

    boolean CompanyFactory::setPasswordMinimumLength($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getPasswordMinimumAge

    boolean|mixed CompanyFactory::getPasswordMinimumAge()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setPasswordMinimumAge

    boolean CompanyFactory::setPasswordMinimumAge($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getPasswordMaximumAge

    boolean|mixed CompanyFactory::getPasswordMaximumAge()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setPasswordMaximumAge

    boolean CompanyFactory::setPasswordMaximumAge($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPAuthenticationType

    integer CompanyFactory::getLDAPAuthenticationType()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPAuthenticationType

    boolean CompanyFactory::setLDAPAuthenticationType($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPHost

    boolean|mixed CompanyFactory::getLDAPHost()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPHost

    boolean CompanyFactory::setLDAPHost($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPPort

    boolean|mixed CompanyFactory::getLDAPPort()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPPort

    boolean CompanyFactory::setLDAPPort($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPBindUserName

    boolean|mixed CompanyFactory::getLDAPBindUserName()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPBindUserName

    boolean CompanyFactory::setLDAPBindUserName($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPBindPassword

    boolean|mixed CompanyFactory::getLDAPBindPassword()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPBindPassword

    boolean CompanyFactory::setLDAPBindPassword($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPBaseDN

    boolean|mixed CompanyFactory::getLDAPBaseDN()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPBaseDN

    boolean CompanyFactory::setLDAPBaseDN($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPBindAttribute

    boolean|mixed CompanyFactory::getLDAPBindAttribute()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPBindAttribute

    boolean CompanyFactory::setLDAPBindAttribute($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPUserFilter

    boolean|mixed CompanyFactory::getLDAPUserFilter()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPUserFilter

    boolean CompanyFactory::setLDAPUserFilter($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getLDAPLoginAttribute

    boolean|mixed CompanyFactory::getLDAPLoginAttribute()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setLDAPLoginAttribute

    boolean CompanyFactory::setLDAPLoginAttribute($value)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $value **mixed**



### getEncoding

    boolean|mixed|string CompanyFactory::getEncoding(boolean $company_id)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $company_id **boolean**



### getDefaultContact

    boolean CompanyFactory::getDefaultContact()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### Validate

    boolean CompanyFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean CompanyFactory::preSave()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### postSave

    boolean CompanyFactory::postSave()





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)




### setObjectFromArray

    boolean CompanyFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array CompanyFactory::getObjectAsArray(null $include_columns)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


#### Arguments
* $include_columns **null**



### addLog

    boolean CompanyFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [CompanyFactory](CompanyFactory)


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



