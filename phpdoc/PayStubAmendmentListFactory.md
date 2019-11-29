PayStubAmendmentListFactory
===============






* Class name: PayStubAmendmentListFactory
* Namespace: 
* Parent class: [PayStubAmendmentFactory](PayStubAmendmentFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'pay_stub_amendment'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'pay_stub_amendment_id_seq'





* Visibility: **protected**


### $user_obj

    public mixed $user_obj = NULL





* Visibility: **public**


### $pay_stub_entry_account_link_obj

    public mixed $pay_stub_entry_account_link_obj = NULL





* Visibility: **public**


### $pay_stub_entry_name_obj

    public mixed $pay_stub_entry_name_obj = NULL





* Visibility: **public**


### $pay_stub_obj

    public mixed $pay_stub_obj = NULL





* Visibility: **public**


### $percent_amount_entry_name_obj

    public mixed $percent_amount_entry_name_obj = NULL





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

    \PayStubAmendmentListFactory PayStubAmendmentListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndStartDateAndEndDate

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByIdAndStartDateAndEndDate(string $id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByCompanyId(string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPayStubEntryNameID

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByPayStubEntryNameID(string $psen_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $psen_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByIdAndCompanyId(string $id, string $company_id, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndUserId

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByIdAndUserId(string $id, string $user_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $user_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserId

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByUserId(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByRecurringPayStubAmendmentId

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByRecurringPayStubAmendmentId(string $recurring_ps_amendment_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $recurring_ps_amendment_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndRecurringPayStubAmendmentIdAndStartDateAndEndDate

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByUserIdAndRecurringPayStubAmendmentIdAndStartDateAndEndDate(string $user_id, string $recurring_ps_amendment_id, integer $start_date, integer $end_date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $recurring_ps_amendment_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndCompanyId

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByUserIdAndCompanyId(string $user_id, string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getIsModifiedByUserIdAndStartDateAndEndDateAndDate

    boolean PayStubAmendmentListFactory::getIsModifiedByUserIdAndStartDateAndEndDateAndDate(string $user_id, integer $start_date, integer $end_date, integer $date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndAuthorizedAndStartDateAndEndDate

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByCompanyIdAndAuthorizedAndStartDateAndEndDate(string $company_id, $authorized, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $authorized **mixed**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndAuthorizedAndStatusIDAndStartDateAndEndDate

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByUserIdAndAuthorizedAndStatusIDAndStartDateAndEndDate(string $user_id, $authorized, $status_id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $authorized **mixed**
* $status_id **mixed**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndAuthorizedAndYTDAdjustmentAndStartDateAndEndDate

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByUserIdAndAuthorizedAndYTDAdjustmentAndStartDateAndEndDate(string $user_id, $authorized, $ytd_adjustment, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $authorized **mixed**
* $ytd_adjustment **mixed**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAmountSumByUserIdAndTypeIdAndAuthorizedAndStartDateAndEndDate

    boolean|integer PayStubAmendmentListFactory::getAmountSumByUserIdAndTypeIdAndAuthorizedAndStartDateAndEndDate(string $user_id, integer $type_id, $authorized, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $type_id **integer**
* $authorized **mixed**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndTypeIdAndAuthorizedAndStartDateAndEndDate

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByUserIdAndTypeIdAndAuthorizedAndStartDateAndEndDate(string $user_id, integer $type_id, $authorized, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $type_id **integer**
* $authorized **mixed**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndPayPeriodScheduleIdAndStatusAndBeforeStartDate

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getByCompanyIdAndPayPeriodScheduleIdAndStatusAndBeforeStartDate(string $company_id, $pay_period_schedule_id, $status_id, $start_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $pay_period_schedule_id **mixed**
* $status_id **mixed** - INT
* $start_date **mixed** - INT
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAmountSumByUserIdAndNameIdAndAuthorizedAndStartDateAndEndDate

    boolean PayStubAmendmentListFactory::getAmountSumByUserIdAndNameIdAndAuthorizedAndStartDateAndEndDate(string $user_id, string $name_id, $authorized, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $name_id **string** - UUID
* $authorized **mixed**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\PayStubAmendmentListFactory PayStubAmendmentListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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

    boolean PayStubAmendmentFactory::getUserObject()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### getPayStubObject

    boolean|null PayStubAmendmentFactory::getPayStubObject()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### getPayStubEntryAccountLinkObject

    boolean|null PayStubAmendmentFactory::getPayStubEntryAccountLinkObject()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### getPayStubEntryNameObject

    boolean|null PayStubAmendmentFactory::getPayStubEntryNameObject()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### getPercentAmountEntryNameObject

    boolean|null PayStubAmendmentFactory::getPercentAmountEntryNameObject()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### getUser

    boolean|mixed PayStubAmendmentFactory::getUser()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setUser

    boolean PayStubAmendmentFactory::setUser(string $value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **string** - UUID



### getPayStubEntryNameId

    boolean|mixed PayStubAmendmentFactory::getPayStubEntryNameId()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setPayStubEntryNameId

    boolean PayStubAmendmentFactory::setPayStubEntryNameId($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### setName

    boolean PayStubAmendmentFactory::setName($name)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $name **mixed**



### getRecurringPayStubAmendmentId

    boolean|mixed PayStubAmendmentFactory::getRecurringPayStubAmendmentId()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setRecurringPayStubAmendmentId

    boolean PayStubAmendmentFactory::setRecurringPayStubAmendmentId(string $value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **string** - UUID



### getEffectiveDate

    boolean|mixed PayStubAmendmentFactory::getEffectiveDate()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setEffectiveDate

    boolean PayStubAmendmentFactory::setEffectiveDate(integer $value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **integer** - EPOCH



### getStatus

    boolean|integer PayStubAmendmentFactory::getStatus()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setStatus

    boolean PayStubAmendmentFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getType

    boolean|integer PayStubAmendmentFactory::getType()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setType

    boolean PayStubAmendmentFactory::setType($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getRate

    null PayStubAmendmentFactory::getRate()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setRate

    boolean PayStubAmendmentFactory::setRate($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getUnits

    null PayStubAmendmentFactory::getUnits()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setUnits

    boolean PayStubAmendmentFactory::setUnits($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getPayStubId

    boolean PayStubAmendmentFactory::getPayStubId()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### getPayStubEntryAmountSum

    string PayStubAmendmentFactory::getPayStubEntryAmountSum(object $pay_stub_obj, string $ids)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $pay_stub_obj **object**
* $ids **string** - UUID



### getCalculatedAmount

    boolean|null|string PayStubAmendmentFactory::getCalculatedAmount(object $pay_stub_obj)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $pay_stub_obj **object**



### getAmount

    null|string PayStubAmendmentFactory::getAmount()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setAmount

    boolean PayStubAmendmentFactory::setAmount($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getPercentAmount

    null PayStubAmendmentFactory::getPercentAmount()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setPercentAmount

    boolean PayStubAmendmentFactory::setPercentAmount($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getPercentAmountEntryNameId

    boolean|mixed PayStubAmendmentFactory::getPercentAmountEntryNameId()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setPercentAmountEntryNameId

    boolean PayStubAmendmentFactory::setPercentAmountEntryNameId(string $value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **string** - UUID



### getDescription

    boolean|mixed PayStubAmendmentFactory::getDescription()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setDescription

    boolean PayStubAmendmentFactory::setDescription($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getPrivateDescription

    boolean|mixed PayStubAmendmentFactory::getPrivateDescription()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setPrivateDescription

    boolean PayStubAmendmentFactory::setPrivateDescription($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getAuthorized

    boolean PayStubAmendmentFactory::getAuthorized()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setAuthorized

    boolean PayStubAmendmentFactory::setAuthorized($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getYTDAdjustment

    boolean PayStubAmendmentFactory::getYTDAdjustment()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setYTDAdjustment

    boolean PayStubAmendmentFactory::setYTDAdjustment($value)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $value **mixed**



### getEnablePayStubStatusChange

    boolean PayStubAmendmentFactory::getEnablePayStubStatusChange()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### setEnablePayStubStatusChange

    boolean PayStubAmendmentFactory::setEnablePayStubStatusChange($bool)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $bool **mixed**



### releaseAllAccruals

    boolean PayStubAmendmentFactory::releaseAllAccruals(string $user_id, integer $effective_date)





* Visibility: **public**
* This method is **static**.
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $user_id **string** - UUID
* $effective_date **integer** - EPOCH



### calcAmount

    string PayStubAmendmentFactory::calcAmount()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### isUnique

    boolean PayStubAmendmentFactory::isUnique()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### preSave

    boolean PayStubAmendmentFactory::preSave()





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)




### Validate

    boolean PayStubAmendmentFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $ignore_warning **boolean**



### setObjectFromArray

    boolean PayStubAmendmentFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array PayStubAmendmentFactory::getObjectAsArray(null $include_columns, boolean $permission_children_ids)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


#### Arguments
* $include_columns **null**
* $permission_children_ids **boolean**



### addLog

    boolean PayStubAmendmentFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [PayStubAmendmentFactory](PayStubAmendmentFactory)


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



