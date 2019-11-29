AccrualPolicyListFactory
===============






* Class name: AccrualPolicyListFactory
* Namespace: 
* Parent class: [AccrualPolicyFactory](AccrualPolicyFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'accrual_policy'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'accrual_policy_id_seq'





* Visibility: **protected**


### $company_obj

    protected mixed $company_obj = NULL





* Visibility: **protected**


### $milestone_objs

    protected mixed $milestone_objs = NULL





* Visibility: **protected**


### $contributing_shift_policy_obj

    protected mixed $contributing_shift_policy_obj = NULL





* Visibility: **protected**


### $user_modifier_obj

    protected mixed $user_modifier_obj = NULL





* Visibility: **protected**


### $length_of_service_contributing_pay_code_policy_obj

    protected mixed $length_of_service_contributing_pay_code_policy_obj = NULL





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

    \AccrualPolicyListFactory AccrualPolicyListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByIdAndCompanyId(string $id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndTypeId

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByCompanyIdAndTypeId(string $id, integer $type_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $type_id **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByCompanyId(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndAccrualPolicyAccount

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByCompanyIdAndAccrualPolicyAccount(string $id, string $accrual_policy_account_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $accrual_policy_account_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPolicyGroupUserIdAndAccrualPolicyAccount

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByPolicyGroupUserIdAndAccrualPolicyAccount(string $user_id, string $accrual_policy_account_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $accrual_policy_account_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndContributingShiftPolicyId

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByCompanyIdAndContributingShiftPolicyId(string $id, string $contributing_shift_policy_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $contributing_shift_policy_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPolicyGroupUserId

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByPolicyGroupUserId(string $user_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPolicyGroupUserIdAndType

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getByPolicyGroupUserIdAndType(string $user_id, integer $type_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $type_id **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getArrayByListFactory

    array|boolean AccrualPolicyListFactory::getArrayByListFactory($lf, boolean $include_blank)





* Visibility: **public**


#### Arguments
* $lf **mixed**
* $include_blank **boolean**



### getByCompanyIdArray

    array|boolean AccrualPolicyListFactory::getByCompanyIdArray(string $company_id, boolean $include_blank)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $include_blank **boolean**



### getAPISearchByCompanyIdAndArrayCriteria

    \AccrualPolicyListFactory|boolean AccrualPolicyListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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

    boolean AccrualPolicyFactory::getCompanyObject()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### getContributingShiftPolicyObject

    boolean AccrualPolicyFactory::getContributingShiftPolicyObject()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### getLengthOfServiceContributingPayCodePolicyObject

    boolean AccrualPolicyFactory::getLengthOfServiceContributingPayCodePolicyObject()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### getCompany

    boolean|mixed AccrualPolicyFactory::getCompany()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setCompany

    boolean AccrualPolicyFactory::setCompany(string $value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **string** - UUID



### getType

    boolean|integer AccrualPolicyFactory::getType()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setType

    boolean AccrualPolicyFactory::setType($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getAccrualPolicyAccount

    boolean|mixed AccrualPolicyFactory::getAccrualPolicyAccount()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setAccrualPolicyAccount

    boolean AccrualPolicyFactory::setAccrualPolicyAccount(string $value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **string** - UUID



### getContributingShiftPolicy

    boolean|mixed AccrualPolicyFactory::getContributingShiftPolicy()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setContributingShiftPolicy

    boolean AccrualPolicyFactory::setContributingShiftPolicy(string $value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **string** - UUID



### getLengthOfServiceContributingPayCodePolicy

    boolean|mixed AccrualPolicyFactory::getLengthOfServiceContributingPayCodePolicy()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setLengthOfServiceContributingPayCodePolicy

    boolean AccrualPolicyFactory::setLengthOfServiceContributingPayCodePolicy(string $value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **string** - UUID



### isUniqueName

    boolean AccrualPolicyFactory::isUniqueName($name)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $name **mixed**



### getName

    boolean|mixed AccrualPolicyFactory::getName()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setName

    boolean AccrualPolicyFactory::setName($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getDescription

    boolean|mixed AccrualPolicyFactory::getDescription()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setDescription

    boolean AccrualPolicyFactory::setDescription($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getEnablePayStubBalanceDisplay

    boolean AccrualPolicyFactory::getEnablePayStubBalanceDisplay()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setEnablePayStubBalanceDisplay

    boolean AccrualPolicyFactory::setEnablePayStubBalanceDisplay($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getMinimumTime

    boolean|integer AccrualPolicyFactory::getMinimumTime()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setMinimumTime

    boolean AccrualPolicyFactory::setMinimumTime($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getMaximumTime

    boolean|integer AccrualPolicyFactory::getMaximumTime()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setMaximumTime

    boolean AccrualPolicyFactory::setMaximumTime($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getApplyFrequency

    boolean|integer AccrualPolicyFactory::getApplyFrequency()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setApplyFrequency

    boolean AccrualPolicyFactory::setApplyFrequency($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getApplyFrequencyMonth

    boolean|mixed AccrualPolicyFactory::getApplyFrequencyMonth()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setApplyFrequencyMonth

    boolean AccrualPolicyFactory::setApplyFrequencyMonth($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getApplyFrequencyDayOfMonth

    boolean|mixed AccrualPolicyFactory::getApplyFrequencyDayOfMonth()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setApplyFrequencyDayOfMonth

    boolean AccrualPolicyFactory::setApplyFrequencyDayOfMonth($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getApplyFrequencyDayOfWeek

    boolean|mixed AccrualPolicyFactory::getApplyFrequencyDayOfWeek()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setApplyFrequencyDayOfWeek

    boolean AccrualPolicyFactory::setApplyFrequencyDayOfWeek($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getApplyFrequencyQuarterMonth

    boolean|mixed AccrualPolicyFactory::getApplyFrequencyQuarterMonth()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setApplyFrequencyQuarterMonth

    boolean AccrualPolicyFactory::setApplyFrequencyQuarterMonth($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getApplyFrequencyHireDate

    boolean AccrualPolicyFactory::getApplyFrequencyHireDate()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setApplyFrequencyHireDate

    boolean AccrualPolicyFactory::setApplyFrequencyHireDate($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getEnableProRateInitialPeriod

    boolean AccrualPolicyFactory::getEnableProRateInitialPeriod()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setEnableProRateInitialPeriod

    boolean AccrualPolicyFactory::setEnableProRateInitialPeriod($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getEnableOpeningBalance

    boolean AccrualPolicyFactory::getEnableOpeningBalance()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setEnableOpeningBalance

    boolean AccrualPolicyFactory::setEnableOpeningBalance($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getMilestoneRolloverHireDate

    boolean AccrualPolicyFactory::getMilestoneRolloverHireDate()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setMilestoneRolloverHireDate

    boolean AccrualPolicyFactory::setMilestoneRolloverHireDate($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getMilestoneRolloverMonth

    boolean|mixed AccrualPolicyFactory::getMilestoneRolloverMonth()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setMilestoneRolloverMonth

    boolean AccrualPolicyFactory::setMilestoneRolloverMonth($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getMilestoneRolloverDayOfMonth

    boolean|mixed AccrualPolicyFactory::getMilestoneRolloverDayOfMonth()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setMilestoneRolloverDayOfMonth

    boolean AccrualPolicyFactory::setMilestoneRolloverDayOfMonth($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getMinimumEmployedDays

    boolean|integer AccrualPolicyFactory::getMinimumEmployedDays()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setMinimumEmployedDays

    boolean AccrualPolicyFactory::setMinimumEmployedDays($value)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $value **mixed**



### getModifiedHireDate

    boolean AccrualPolicyFactory::getModifiedHireDate(object $u_obj, object $modifier_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $u_obj **object**
* $modifier_obj **object**



### getMilestoneRolloverDate

    boolean|false|integer AccrualPolicyFactory::getMilestoneRolloverDate(object $u_obj, object $modifier_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $u_obj **object**
* $modifier_obj **object**



### getCurrentMilestoneRolloverDate

    boolean|false|integer AccrualPolicyFactory::getCurrentMilestoneRolloverDate(integer $epoch, object $u_obj, boolean $use_previous_year_date)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $epoch **integer** - EPOCH
* $u_obj **object**
* $use_previous_year_date **boolean**



### getAccrualRatePerTimeFrequency

    boolean|float|string AccrualPolicyFactory::getAccrualRatePerTimeFrequency($accrual_rate, null $annual_pay_periods)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $accrual_rate **mixed**
* $annual_pay_periods **null**



### inRolloverFrequencyWindow

    boolean AccrualPolicyFactory::inRolloverFrequencyWindow(integer $current_epoch, $offset, object $u_obj, integer $pay_period_start_date)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $current_epoch **integer** - EPOCH
* $offset **mixed**
* $u_obj **object**
* $pay_period_start_date **integer** - EPOCH



### getApplyFrequencyWindowDates

    array|boolean AccrualPolicyFactory::getApplyFrequencyWindowDates(integer $current_epoch, $offset, integer $pay_period_dates, object $u_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $current_epoch **integer** - EPOCH
* $offset **mixed**
* $pay_period_dates **integer** - EPOCH
* $u_obj **object**



### getProRateInitialFrequencyWindow

    float AccrualPolicyFactory::getProRateInitialFrequencyWindow($input_amount, integer $current_epoch, $offset, integer $pay_period_dates, object $u_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $input_amount **mixed**
* $current_epoch **integer** - EPOCH
* $offset **mixed**
* $pay_period_dates **integer** - EPOCH
* $u_obj **object**



### isInitialApplyFrequencyWindow

    boolean AccrualPolicyFactory::isInitialApplyFrequencyWindow(integer $current_epoch, $offset, integer $pay_period_dates, object $u_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $current_epoch **integer** - EPOCH
* $offset **mixed**
* $pay_period_dates **integer** - EPOCH
* $u_obj **object**



### inApplyFrequencyWindow

    boolean AccrualPolicyFactory::inApplyFrequencyWindow(integer $current_epoch, $offset, integer $pay_period_dates, object $u_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $current_epoch **integer** - EPOCH
* $offset **mixed**
* $pay_period_dates **integer** - EPOCH
* $u_obj **object**



### getWorkedTimeByUserIdAndEndDate

    boolean|integer AccrualPolicyFactory::getWorkedTimeByUserIdAndEndDate(string $user_id, integer $start_date, integer $end_date)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### isHourBasedLengthOfService

    boolean AccrualPolicyFactory::isHourBasedLengthOfService()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### getAccrualPolicyUserModifierObject

    boolean|null AccrualPolicyFactory::getAccrualPolicyUserModifierObject(object $u_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $u_obj **object**



### getActiveMilestoneObject

    boolean AccrualPolicyFactory::getActiveMilestoneObject(object $u_obj, integer $epoch, integer $worked_time, boolean $modifier_obj)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $u_obj **object**
* $epoch **integer** - EPOCH
* $worked_time **integer**
* $modifier_obj **boolean**



### getCurrentAccrualBalance

    boolean|integer AccrualPolicyFactory::getCurrentAccrualBalance(string $user_id, string $accrual_policy_account_id)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $user_id **string** - UUID
* $accrual_policy_account_id **string** - UUID



### calcAccrualAmount

    boolean|float|integer|string AccrualPolicyFactory::calcAccrualAmount(object $milestone_obj, $total_time, $annual_pay_periods)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $milestone_obj **object**
* $total_time **mixed**
* $annual_pay_periods **mixed**



### getPayPeriodArray

    array AccrualPolicyFactory::getPayPeriodArray(object $pps_obj, object $u_obj, integer $start_epoch, integer $end_epoch)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $pps_obj **object**
* $u_obj **object**
* $start_epoch **integer** - EPOCH
* $end_epoch **integer** - EPOCH



### getPayPeriodDatesFromArray

    boolean|mixed AccrualPolicyFactory::getPayPeriodDatesFromArray($pay_period_arr, integer $epoch)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $pay_period_arr **mixed**
* $epoch **integer** - EPOCH



### getAccrualBalanceWithProjection

    array AccrualPolicyFactory::getAccrualBalanceWithProjection(object $u_obj, integer $epoch, $current_time, integer $previous_time, boolean $other_policy_balance_arr)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $u_obj **object**
* $epoch **integer** - EPOCH
* $current_time **mixed**
* $previous_time **integer**
* $other_policy_balance_arr **boolean**



### getProjectedAccrualAmount

    boolean|float|integer|string AccrualPolicyFactory::getProjectedAccrualAmount(object $u_obj, integer $start_epoch, integer $end_epoch)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $u_obj **object**
* $start_epoch **integer** - EPOCH
* $end_epoch **integer** - EPOCH



### calcAccrualPolicyTime

    boolean|float|integer|string AccrualPolicyFactory::calcAccrualPolicyTime(object $u_obj, integer $epoch, $offset, object $pps_obj, $pay_period_arr, $accrual_balance, boolean $update_records)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $u_obj **object**
* $epoch **integer** - EPOCH
* $offset **mixed**
* $pps_obj **object**
* $pay_period_arr **mixed**
* $accrual_balance **mixed**
* $update_records **boolean**



### addAccrualPolicyTime

    boolean AccrualPolicyFactory::addAccrualPolicyTime(integer $epoch, integer $offset, boolean $user_ids)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $epoch **integer** - EPOCH
* $offset **integer**
* $user_ids **boolean**



### Validate

    boolean AccrualPolicyFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean AccrualPolicyFactory::preSave()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### postSave

    boolean AccrualPolicyFactory::postSave()





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)




### setObjectFromArray

    boolean AccrualPolicyFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array AccrualPolicyFactory::getObjectAsArray(null $include_columns)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


#### Arguments
* $include_columns **null**



### addLog

    boolean AccrualPolicyFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [AccrualPolicyFactory](AccrualPolicyFactory)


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



