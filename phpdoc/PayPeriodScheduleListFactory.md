PayPeriodScheduleListFactory
===============






* Class name: PayPeriodScheduleListFactory
* Namespace: 
* Parent class: [PayPeriodScheduleFactory](PayPeriodScheduleFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'pay_period_schedule'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'pay_period_schedule_id_seq'





* Visibility: **protected**


### $holiday_epochs

    protected mixed $holiday_epochs = array()





* Visibility: **protected**


### $create_initial_pay_periods

    protected mixed $create_initial_pay_periods = FALSE





* Visibility: **protected**


### $enable_create_initial_pay_periods

    protected mixed $enable_create_initial_pay_periods = TRUE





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

    \PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserId

    boolean|\PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getByUserId(string $user_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getByCompanyId(string $id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndUserId

    boolean|\PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getByCompanyIdAndUserId(string $company_id, string $user_ids, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_ids **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    boolean|\PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getByIdAndCompanyId(string $id, string $company_id, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPayPeriodIdAndCompanyId

    boolean|\PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getByPayPeriodIdAndCompanyId(string $id, string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdArray

    array|boolean PayPeriodScheduleListFactory::getByCompanyIdArray(string $company_id, boolean $include_blank)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $include_blank **boolean**



### getArrayByListFactory

    array|boolean PayPeriodScheduleListFactory::getArrayByListFactory($lf, boolean $include_blank)





* Visibility: **public**


#### Arguments
* $lf **mixed**
* $include_blank **boolean**



### getUserToPayPeriodScheduleMapArrayByListFactory

    array|boolean PayPeriodScheduleListFactory::getUserToPayPeriodScheduleMapArrayByListFactory($lf)





* Visibility: **public**


#### Arguments
* $lf **mixed**



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\PayPeriodScheduleListFactory PayPeriodScheduleListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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



### getCompany

    boolean|mixed PayPeriodScheduleFactory::getCompany()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setCompany

    boolean PayPeriodScheduleFactory::setCompany(string $value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **string** - UUID



### getType

    boolean|integer PayPeriodScheduleFactory::getType()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setType

    boolean PayPeriodScheduleFactory::setType($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getStartWeekDay

    boolean|integer PayPeriodScheduleFactory::getStartWeekDay()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setStartWeekDay

    boolean PayPeriodScheduleFactory::setStartWeekDay($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getShiftAssignedDay

    boolean|integer PayPeriodScheduleFactory::getShiftAssignedDay()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setShiftAssignedDay

    boolean PayPeriodScheduleFactory::setShiftAssignedDay($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### isUniqueName

    boolean PayPeriodScheduleFactory::isUniqueName($name)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $name **mixed**



### getName

    boolean|mixed PayPeriodScheduleFactory::getName()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setName

    boolean PayPeriodScheduleFactory::setName($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getDescription

    boolean|mixed PayPeriodScheduleFactory::getDescription()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setDescription

    boolean PayPeriodScheduleFactory::setDescription($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getStartDayOfWeek

    boolean PayPeriodScheduleFactory::getStartDayOfWeek(boolean $raw)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $raw **boolean**



### setStartDayOfWeek

    boolean PayPeriodScheduleFactory::setStartDayOfWeek($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTransactionDate

    boolean|mixed PayPeriodScheduleFactory::getTransactionDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTransactionDate

    boolean PayPeriodScheduleFactory::setTransactionDate($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### convertLastDayOfMonth

    integer PayPeriodScheduleFactory::convertLastDayOfMonth($val)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $val **mixed**



### getPrimaryDayOfMonth

    boolean|mixed PayPeriodScheduleFactory::getPrimaryDayOfMonth()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setPrimaryDayOfMonth

    boolean PayPeriodScheduleFactory::setPrimaryDayOfMonth($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getSecondaryDayOfMonth

    boolean|mixed PayPeriodScheduleFactory::getSecondaryDayOfMonth()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setSecondaryDayOfMonth

    boolean PayPeriodScheduleFactory::setSecondaryDayOfMonth($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getPrimaryTransactionDayOfMonth

    boolean|mixed PayPeriodScheduleFactory::getPrimaryTransactionDayOfMonth()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setPrimaryTransactionDayOfMonth

    boolean PayPeriodScheduleFactory::setPrimaryTransactionDayOfMonth($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getSecondaryTransactionDayOfMonth

    boolean|mixed PayPeriodScheduleFactory::getSecondaryTransactionDayOfMonth()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setSecondaryTransactionDayOfMonth

    boolean PayPeriodScheduleFactory::setSecondaryTransactionDayOfMonth($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTransactionDateBusinessDay

    boolean|integer PayPeriodScheduleFactory::getTransactionDateBusinessDay()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTransactionDateBusinessDay

    boolean PayPeriodScheduleFactory::setTransactionDateBusinessDay($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getAnchorDate

    boolean|integer PayPeriodScheduleFactory::getAnchorDate(boolean $raw)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $raw **boolean**



### setAnchorDate

    boolean PayPeriodScheduleFactory::setAnchorDate(integer $value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **integer** - EPOCH



### getDayStartTime

    boolean|integer PayPeriodScheduleFactory::getDayStartTime()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setDayStartTime

    boolean PayPeriodScheduleFactory::setDayStartTime($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTimeZoneOptions

    mixed PayPeriodScheduleFactory::getTimeZoneOptions()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getTimeZone

    boolean|mixed PayPeriodScheduleFactory::getTimeZone()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTimeZone

    boolean PayPeriodScheduleFactory::setTimeZone($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### setOriginalTimeZone

    boolean PayPeriodScheduleFactory::setOriginalTimeZone()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setPayPeriodTimeZone

    boolean PayPeriodScheduleFactory::setPayPeriodTimeZone()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getNewDayTriggerTime

    boolean|integer PayPeriodScheduleFactory::getNewDayTriggerTime()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setNewDayTriggerTime

    boolean PayPeriodScheduleFactory::setNewDayTriggerTime($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getMaximumShiftTime

    boolean|integer PayPeriodScheduleFactory::getMaximumShiftTime()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setMaximumShiftTime

    boolean PayPeriodScheduleFactory::setMaximumShiftTime($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getAnnualPayPeriods

    boolean|integer PayPeriodScheduleFactory::getAnnualPayPeriods()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setAnnualPayPeriods

    boolean PayPeriodScheduleFactory::setAnnualPayPeriods($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTimeSheetVerifyType

    boolean|integer PayPeriodScheduleFactory::getTimeSheetVerifyType()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTimeSheetVerifyType

    boolean PayPeriodScheduleFactory::setTimeSheetVerifyType($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTimeSheetVerifyBeforeEndDate

    boolean|string PayPeriodScheduleFactory::getTimeSheetVerifyBeforeEndDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTimeSheetVerifyBeforeEndDate

    boolean PayPeriodScheduleFactory::setTimeSheetVerifyBeforeEndDate($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTimeSheetVerifyBeforeTransactionDate

    boolean|string PayPeriodScheduleFactory::getTimeSheetVerifyBeforeTransactionDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTimeSheetVerifyBeforeTransactionDate

    boolean PayPeriodScheduleFactory::setTimeSheetVerifyBeforeTransactionDate($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTimeSheetVerifyNoticeBeforeTransactionDate

    boolean|integer PayPeriodScheduleFactory::getTimeSheetVerifyNoticeBeforeTransactionDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTimeSheetVerifyNoticeBeforeTransactionDate

    boolean PayPeriodScheduleFactory::setTimeSheetVerifyNoticeBeforeTransactionDate($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getTimeSheetVerifyNoticeEmail

    boolean PayPeriodScheduleFactory::getTimeSheetVerifyNoticeEmail()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setTimeSheetVerifyNoticeEmail

    boolean PayPeriodScheduleFactory::setTimeSheetVerifyNoticeEmail($value)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $value **mixed**



### getUser

    array|boolean PayPeriodScheduleFactory::getUser()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setUser

    boolean PayPeriodScheduleFactory::setUser(string $ids)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $ids **string** - UUID



### getTransactionBusinessDay

    integer PayPeriodScheduleFactory::getTransactionBusinessDay(integer $epoch)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH



### getNextPayPeriod

    boolean PayPeriodScheduleFactory::getNextPayPeriod(integer $end_date)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $end_date **integer** - EPOCH



### createNextPayPeriod

    boolean PayPeriodScheduleFactory::createNextPayPeriod(integer $end_date, null $offset, boolean $enable_import_data)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $end_date **integer** - EPOCH
* $offset **null**
* $enable_import_data **boolean**



### getNextStartDate

    boolean PayPeriodScheduleFactory::getNextStartDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getNextEndDate

    boolean PayPeriodScheduleFactory::getNextEndDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getNextTransactionDate

    boolean PayPeriodScheduleFactory::getNextTransactionDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getNextAdvanceEndDate

    boolean PayPeriodScheduleFactory::getNextAdvanceEndDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getNextAdvanceTransactionDate

    boolean PayPeriodScheduleFactory::getNextAdvanceTransactionDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getNextPrimary

    boolean PayPeriodScheduleFactory::getNextPrimary()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### getHireAdjustedAnnualPayPeriods

    boolean|float|integer|mixed PayPeriodScheduleFactory::getHireAdjustedAnnualPayPeriods(integer $epoch, integer $hire_date)

Get the annual pay periods adjusted for the employees hire date.

This is *required* in CompanyDeduction FormulaType=20 situations.

* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH Must be a TRANSACTION DATE of a Pay Period
* $hire_date **integer** - EPOCH Hire date of employee



### getHireAdjustedCurrentPayPeriodNumber

    boolean|float|integer|mixed PayPeriodScheduleFactory::getHireAdjustedCurrentPayPeriodNumber(integer $epoch, integer $end_date_epoch, integer $hire_date)

Get the current pay period number adjusted for the employees hire date.

This is *required* in CompanyDeduction FormulaType=20 situations.

* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH Must be a TRANSACTION DATE of a Pay Period
* $end_date_epoch **integer** - EPOCH Must be a END DATE of a Pay Period
* $hire_date **integer** - EPOCH Hire date of employee



### getHiredPayPeriodNumberAdjustment

    boolean|float|integer|mixed PayPeriodScheduleFactory::getHiredPayPeriodNumberAdjustment(integer $epoch, integer $hire_date)

Get the pay period number that the employee was hired on. This starts at 0 so it can be added to getHireAdjustedCurrentPayPeriodNumber() to get the total annual pay periods.

This is *required* in CompanyDeduction FormulaType=20 situations.

* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH Must be a TRANSACTION DATE of a Pay Period
* $hire_date **integer** - EPOCH Hire date of employee



### getCurrentPayPeriodNumber

    boolean|float|integer|mixed PayPeriodScheduleFactory::getCurrentPayPeriodNumber(integer $epoch, integer $end_date_epoch)

Pay period number functionality is deprecated, it causes too many problems for little or no benefit.

Its also impossible to properly handle in custom situations where pay periods may be adjusted.
However it is *required* in CompanyDeduction FormulaType=20 situations.

* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH Must be a TRANSACTION DATE of a Pay Period
* $end_date_epoch **integer** - EPOCH Must be a END DATE of a Pay Period



### calcAnnualPayPeriods

    boolean|float|integer PayPeriodScheduleFactory::calcAnnualPayPeriods(integer $type_id)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $type_id **integer** - ID



### detectPayPeriodScheduleDates

    array|boolean PayPeriodScheduleFactory::detectPayPeriodScheduleDates(integer $type_id, integer $start_date)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $type_id **integer**
* $start_date **integer** - EPOCH



### detectPayPeriodScheduleSettings

    boolean PayPeriodScheduleFactory::detectPayPeriodScheduleSettings(integer $type_id, integer $example_dates)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $type_id **integer**
* $example_dates **integer** - EPOCH



### getShiftAssignedDate

    mixed PayPeriodScheduleFactory::getShiftAssignedDate(integer $start_epoch, integer $end_epoch, boolean $shift_assigned_day_id)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $start_epoch **integer** - EPOCH
* $end_epoch **integer** - EPOCH
* $shift_assigned_day_id **boolean**



### getStartAndEndDateRangeFromPastPayPeriods

    mixed PayPeriodScheduleFactory::getStartAndEndDateRangeFromPastPayPeriods($date_stamp, $total_pay_periods)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $date_stamp **mixed**
* $total_pay_periods **mixed**



### getShiftData

    array|boolean PayPeriodScheduleFactory::getShiftData(integer $date_stamp, string $user_id, integer $epoch, null $filter, object $tmp_punch_control_obj, null $maximum_shift_time, null $new_shift_trigger_time, null $plf, boolean $ignore_future_punches)

Returns shift data according to the pay period schedule criteria for use
in determining which day punches belong to.



* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $date_stamp **integer** - EPOCH
* $user_id **string** - UUID
* $epoch **integer** - EPOCH
* $filter **null**
* $tmp_punch_control_obj **object**
* $maximum_shift_time **null**
* $new_shift_trigger_time **null**
* $plf **null**
* $ignore_future_punches **boolean**



### importData

    boolean PayPeriodScheduleFactory::importData(boolean $user_ids)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $user_ids **boolean**



### getEnableInitialPayPeriods

    boolean PayPeriodScheduleFactory::getEnableInitialPayPeriods()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setEnableInitialPayPeriods

    boolean PayPeriodScheduleFactory::setEnableInitialPayPeriods($val)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $val **mixed**



### getCreateInitialPayPeriods

    boolean PayPeriodScheduleFactory::getCreateInitialPayPeriods()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setCreateInitialPayPeriods

    boolean PayPeriodScheduleFactory::setCreateInitialPayPeriods($val)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $val **mixed**



### forceClosePreviousPayPeriods

    boolean PayPeriodScheduleFactory::forceClosePreviousPayPeriods(integer $date)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $date **integer** - EPOCH



### getFirstPayPeriodStartDate

    boolean|integer PayPeriodScheduleFactory::getFirstPayPeriodStartDate()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### preSave

    boolean PayPeriodScheduleFactory::preSave()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### Validate

    boolean PayPeriodScheduleFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $ignore_warning **boolean**



### postSave

    boolean PayPeriodScheduleFactory::postSave()





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)




### setObjectFromArray

    boolean PayPeriodScheduleFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array PayPeriodScheduleFactory::getObjectAsArray(null $include_columns)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


#### Arguments
* $include_columns **null**



### addLog

    boolean PayPeriodScheduleFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [PayPeriodScheduleFactory](PayPeriodScheduleFactory)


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



