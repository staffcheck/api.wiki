UserDateTotalListFactory
===============






* Class name: UserDateTotalListFactory
* Namespace: 
* Parent class: [UserDateTotalFactory](UserDateTotalFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'user_date_total'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'user_date_total_id_seq'





* Visibility: **protected**


### $user_obj

    protected mixed $user_obj = NULL





* Visibility: **protected**


### $pay_period_obj

    protected mixed $pay_period_obj = NULL





* Visibility: **protected**


### $punch_control_obj

    protected mixed $punch_control_obj = NULL





* Visibility: **protected**


### $job_obj

    protected mixed $job_obj = NULL





* Visibility: **protected**


### $job_item_obj

    protected mixed $job_item_obj = NULL





* Visibility: **protected**


### $pay_code_obj

    protected mixed $pay_code_obj = NULL





* Visibility: **protected**


### $alternate_date_stamps

    public mixed $alternate_date_stamps = NULL





* Visibility: **public**


### $calc_system_total_time

    protected mixed $calc_system_total_time = FALSE





* Visibility: **protected**


### $timesheet_verification_check

    protected mixed $timesheet_verification_check = FALSE





* Visibility: **protected**


### $calc_future_week

    public mixed $calc_future_week = FALSE





* Visibility: **public**
* This property is **static**.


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

    \UserDateTotalListFactory UserDateTotalListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIDAndCompanyId

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByIDAndCompanyId(string $id, string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByCompanyId(string $id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### deleteByUserIdAndDateStampAndObjectTypeAndOverrideAndMisMatchPunchControlDateStamp

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::deleteByUserIdAndDateStampAndObjectTypeAndOverrideAndMisMatchPunchControlDateStamp(string $user_id, integer $date_stamp, integer $object_type_id, boolean $override)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $object_type_id **integer**
* $override **boolean**



### getLastByUserIdAndObjectType

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getLastByUserIdAndObjectType(string $user_id, integer $object_type_id, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $object_type_id **integer**
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getNextByUserIdAndObjectTypeAndEpoch

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getNextByUserIdAndObjectTypeAndEpoch(string $user_id, integer $object_type_id, $date_stamp, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $object_type_id **integer**
* $date_stamp **mixed**
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndDateStampAndObjectType

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByUserIdAndDateStampAndObjectType(string $user_id, integer $date_stamp, integer $object_type_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $object_type_id **integer**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndDateStampAndObjectTypeAndPunchControlIdAndOverride

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByUserIdAndDateStampAndObjectTypeAndPunchControlIdAndOverride(string $user_id, integer $date_stamp, $object_type, string $punch_control_id, boolean $override, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $object_type **mixed**
* $punch_control_id **string** - UUID
* $override **boolean**
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndDateStampAndObjectTypeAndPayCodeIdAndOverride

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByUserIdAndDateStampAndObjectTypeAndPayCodeIdAndOverride(string $user_id, integer $date_stamp, $object_type, string $pay_code_id, boolean $override, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $object_type **mixed**
* $pay_code_id **string** - UUID
* $override **boolean**
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndDateStampAndOldDateStampAndPunchControlId

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByUserIdAndDateStampAndOldDateStampAndPunchControlId(string $user_id, integer $date_stamp, integer $old_date_stamp, string $punch_control_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $old_date_stamp **integer** - EPOCH
* $punch_control_id **string** - UUID



### getTotalSumByUserIdAndDateStamp

    boolean|integer UserDateTotalListFactory::getTotalSumByUserIdAndDateStamp(string $user_id, integer $date_stamp)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH



### getTotalSumByUserIdAndDateStampAndObjectType

    boolean|integer UserDateTotalListFactory::getTotalSumByUserIdAndDateStampAndObjectType(string $user_id, integer $date_stamp, integer $object_type_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $object_type_id **integer**



### getWeekRegularTimeSumByUserIDAndEpochAndStartWeekEpoch

    boolean|integer UserDateTotalListFactory::getWeekRegularTimeSumByUserIDAndEpochAndStartWeekEpoch(string $user_id, integer $epoch, integer $week_start_epoch)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $epoch **integer** - EPOCH
* $week_start_epoch **integer** - EPOCH



### getWeekWorkedTimeSumByUserIDAndEpochAndStartWeekEpoch

    boolean|integer UserDateTotalListFactory::getWeekWorkedTimeSumByUserIDAndEpochAndStartWeekEpoch(string $user_id, integer $epoch, integer $week_start_epoch)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $epoch **integer** - EPOCH
* $week_start_epoch **integer** - EPOCH



### getByCompanyIDAndUserIdAndObjectTypeAndStartDateAndEndDate

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByCompanyIDAndUserIdAndObjectTypeAndStartDateAndEndDate(string $company_id, string $user_id, integer $object_type_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $object_type_id **integer**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getMidDayExceptionsByStartDateAndEndDateAndPayPeriodStatus

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getMidDayExceptionsByStartDateAndEndDateAndPayPeriodStatus(integer $start_date, integer $end_date, integer $pay_period_status_id, boolean $user_id)





* Visibility: **public**


#### Arguments
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $pay_period_status_id **integer**
* $user_id **boolean**



### getWorkedTimeSumByUserIDAndStartDateAndEndDate

    boolean|integer UserDateTotalListFactory::getWorkedTimeSumByUserIDAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getTotalTimeSumByUserIDAndPayCodeIDAndStartDateAndEndDate

    boolean|integer UserDateTotalListFactory::getTotalTimeSumByUserIDAndPayCodeIDAndStartDateAndEndDate(string $user_id, string $pay_code_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $pay_code_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getSumByUserIDAndObjectTypeIDAndPayCodeIDAndStartDateAndEndDate

    boolean UserDateTotalListFactory::getSumByUserIDAndObjectTypeIDAndPayCodeIDAndStartDateAndEndDate(string $user_id, integer $object_type_id, string $pay_code_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $object_type_id **integer**
* $pay_code_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getRegularTimeSumByUserIDAndStartDateAndEndDate

    boolean|integer UserDateTotalListFactory::getRegularTimeSumByUserIDAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getAbsenceTimeSumByUserIDAndAbsenceIDAndStartDateAndEndDate

    boolean|integer UserDateTotalListFactory::getAbsenceTimeSumByUserIDAndAbsenceIDAndStartDateAndEndDate(string $user_id, string $absence_policy_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $absence_policy_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getPaidAbsenceTimeSumByUserIDAndStartDateAndEndDate

    boolean|integer UserDateTotalListFactory::getPaidAbsenceTimeSumByUserIDAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getDaysWorkedByUserIDAndStartDateAndEndDate

    boolean UserDateTotalListFactory::getDaysWorkedByUserIDAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getDaysWorkedRegularTimeByUserIDAndStartDateAndEndDate

    boolean UserDateTotalListFactory::getDaysWorkedRegularTimeByUserIDAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getDaysPaidAbsenceByUserIDAndStartDateAndEndDate

    boolean UserDateTotalListFactory::getDaysPaidAbsenceByUserIDAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH



### getDaysWorkedByUserIDAndStartDateAndEndDateAndDayOfWeek

    boolean|integer UserDateTotalListFactory::getDaysWorkedByUserIDAndStartDateAndEndDateAndDayOfWeek(string $user_id, integer $start_date, integer $end_date, $day_of_week)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $day_of_week **mixed**



### getDaysWorkedByUserIDAndDateStamps

    boolean|integer UserDateTotalListFactory::getDaysWorkedByUserIDAndDateStamps(string $user_id, integer $date_stamps)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamps **integer** - EPOCH



### getWorkedUsersByPayPeriodId

    boolean|integer UserDateTotalListFactory::getWorkedUsersByPayPeriodId(string $pay_period_id)





* Visibility: **public**


#### Arguments
* $pay_period_id **string** - UUID



### getTimeSumByUserIDAndPayPeriodId

    boolean|integer UserDateTotalListFactory::getTimeSumByUserIDAndPayPeriodId(string $user_id, string $pay_period_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $pay_period_id **string** - UUID



### getWorkedTimeSumByUserIDAndPayPeriodId

    boolean|integer UserDateTotalListFactory::getWorkedTimeSumByUserIDAndPayPeriodId(string $user_id, string $pay_period_id)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $pay_period_id **string** - UUID



### getTotalByPayPeriodIdAndObjectTypeAndOverride

    boolean|integer UserDateTotalListFactory::getTotalByPayPeriodIdAndObjectTypeAndOverride(string $pay_period_id, $object_type_id, $override)





* Visibility: **public**


#### Arguments
* $pay_period_id **string** - UUID
* $object_type_id **mixed**
* $override **mixed**



### getByPayCodeId

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByPayCodeId(string $pay_code_id, integer $limit, array $where, array $order)





* Visibility: **public**


#### Arguments
* $pay_code_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndPayPeriodIdAndEndDate

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getByUserIdAndPayPeriodIdAndEndDate(string $user_id, string $pay_period_id, integer $end_date)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $pay_period_id **string** - UUID
* $end_date **integer** - EPOCH



### getAccrualOrphansByUserIdAndPayCodeIdAndAccrualPolicyAccountIdAndStartDateAndEndDate

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getAccrualOrphansByUserIdAndPayCodeIdAndAccrualPolicyAccountIdAndStartDateAndEndDate(string $user_id, string $pay_code_id, string $accrual_policy_account_id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $pay_code_id **string** - UUID
* $accrual_policy_account_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getReportByStartDateAndEndDateAndJobList

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getReportByStartDateAndEndDateAndJobList(integer $start_date, integer $end_date, string $job_ids, array $order)





* Visibility: **public**


#### Arguments
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $job_ids **string** - UUID
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAffordableCareReportByCompanyIdAndArrayCriteria

    \UserDateTotalListFactory UserDateTotalListFactory::getAffordableCareReportByCompanyIdAndArrayCriteria(string $company_id, $filter_data, $type, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $type **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getTimesheetSummaryReportByCompanyIdAndArrayCriteria

    \UserDateTotalListFactory UserDateTotalListFactory::getTimesheetSummaryReportByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getTimesheetDetailReportByCompanyIdAndArrayCriteria

    \UserDateTotalListFactory UserDateTotalListFactory::getTimesheetDetailReportByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getJobDetailReportByCompanyIdAndArrayCriteria

    \UserDateTotalListFactory UserDateTotalListFactory::getJobDetailReportByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getGeneralLedgerReportByCompanyIdAndArrayCriteria

    \UserDateTotalListFactory UserDateTotalListFactory::getGeneralLedgerReportByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\UserDateTotalListFactory UserDateTotalListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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

    boolean UserDateTotalFactory::getUserObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getPayPeriodObject

    boolean UserDateTotalFactory::getPayPeriodObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getPunchControlObject

    boolean UserDateTotalFactory::getPunchControlObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getPayCodeObject

    boolean UserDateTotalFactory::getPayCodeObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getJobObject

    boolean UserDateTotalFactory::getJobObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getJobItemObject

    boolean UserDateTotalFactory::getJobItemObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getUser

    mixed UserDateTotalFactory::getUser()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setUser

    boolean UserDateTotalFactory::setUser(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getPayPeriod

    boolean|mixed UserDateTotalFactory::getPayPeriod()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setPayPeriod

    boolean UserDateTotalFactory::setPayPeriod(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getDateStamp

    boolean UserDateTotalFactory::getDateStamp(boolean $raw)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $raw **boolean**



### setDateStamp

    boolean UserDateTotalFactory::setDateStamp(integer $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **integer** - EPOCH



### getPunchControlID

    boolean|mixed UserDateTotalFactory::getPunchControlID()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setPunchControlID

    boolean UserDateTotalFactory::setPunchControlID(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getStatus

    integer UserDateTotalFactory::getStatus()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getType

    boolean|integer UserDateTotalFactory::getType()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getObjectType

    boolean|integer UserDateTotalFactory::getObjectType()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setObjectType

    boolean UserDateTotalFactory::setObjectType($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getSourceObjectListFactory

    boolean|object UserDateTotalFactory::getSourceObjectListFactory(integer $object_type_id)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $object_type_id **integer**



### getSourceObjectObject

    boolean UserDateTotalFactory::getSourceObjectObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getSourceObject

    boolean|mixed UserDateTotalFactory::getSourceObject()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setSourceObject

    boolean UserDateTotalFactory::setSourceObject(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getPayCode

    boolean|mixed UserDateTotalFactory::getPayCode()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setPayCode

    boolean UserDateTotalFactory::setPayCode(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getTimeCategory

    array UserDateTotalFactory::getTimeCategory(boolean $include_total, boolean $report_columns)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $include_total **boolean**
* $report_columns **boolean**



### getBranch

    boolean|mixed UserDateTotalFactory::getBranch()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setBranch

    boolean UserDateTotalFactory::setBranch(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getDepartment

    boolean|mixed UserDateTotalFactory::getDepartment()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setDepartment

    boolean UserDateTotalFactory::setDepartment(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getJob

    boolean|mixed UserDateTotalFactory::getJob()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setJob

    boolean UserDateTotalFactory::setJob(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getJobItem

    boolean|mixed UserDateTotalFactory::getJobItem()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setJobItem

    boolean UserDateTotalFactory::setJobItem(string $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **string** - UUID



### getQuantity

    boolean|float UserDateTotalFactory::getQuantity()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setQuantity

    boolean UserDateTotalFactory::setQuantity($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getBadQuantity

    boolean|float UserDateTotalFactory::getBadQuantity()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setBadQuantity

    boolean UserDateTotalFactory::setBadQuantity($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getStartType

    boolean|integer UserDateTotalFactory::getStartType()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setStartType

    boolean UserDateTotalFactory::setStartType($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getStartTimeStamp

    boolean UserDateTotalFactory::getStartTimeStamp(boolean $raw)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $raw **boolean**



### setStartTimeStamp

    boolean UserDateTotalFactory::setStartTimeStamp(integer $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **integer** - EPOCH



### getEndType

    boolean|integer UserDateTotalFactory::getEndType()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEndType

    boolean UserDateTotalFactory::setEndType($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getEndTimeStamp

    boolean UserDateTotalFactory::getEndTimeStamp(boolean $raw)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $raw **boolean**



### setEndTimeStamp

    boolean UserDateTotalFactory::setEndTimeStamp(integer $value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **integer** - EPOCH



### getTotalTime

    boolean|integer UserDateTotalFactory::getTotalTime()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setTotalTime

    boolean UserDateTotalFactory::setTotalTime($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### calcTotalTime

    boolean UserDateTotalFactory::calcTotalTime()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getActualTotalTime

    boolean|integer UserDateTotalFactory::getActualTotalTime()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setActualTotalTime

    boolean UserDateTotalFactory::setActualTotalTime($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getCurrency

    boolean|mixed UserDateTotalFactory::getCurrency()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setCurrency

    boolean UserDateTotalFactory::setCurrency(string $id, boolean $disable_rate_lookup)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $id **string** - UUID
* $disable_rate_lookup **boolean**



### getCurrencyRate

    boolean|mixed UserDateTotalFactory::getCurrencyRate()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setCurrencyRate

    boolean UserDateTotalFactory::setCurrencyRate($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getBaseHourlyRate

    boolean|mixed UserDateTotalFactory::getBaseHourlyRate()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setBaseHourlyRate

    boolean UserDateTotalFactory::setBaseHourlyRate($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getHourlyRate

    boolean|mixed UserDateTotalFactory::getHourlyRate()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setHourlyRate

    boolean UserDateTotalFactory::setHourlyRate($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getTotalTimeAmount

    boolean|mixed UserDateTotalFactory::getTotalTimeAmount()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setTotalTimeAmount

    boolean UserDateTotalFactory::setTotalTimeAmount($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### calcTotalTimeAmount

    string UserDateTotalFactory::calcTotalTimeAmount()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getHourlyRateWithBurden

    boolean|mixed UserDateTotalFactory::getHourlyRateWithBurden()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setHourlyRateWithBurden

    boolean UserDateTotalFactory::setHourlyRateWithBurden($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getTotalTimeAmountWithBurden

    boolean|mixed UserDateTotalFactory::getTotalTimeAmountWithBurden()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setTotalTimeAmountWithBurden

    boolean UserDateTotalFactory::setTotalTimeAmountWithBurden($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### calcTotalTimeAmountWithBurden

    string UserDateTotalFactory::calcTotalTimeAmountWithBurden()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getOverride

    boolean UserDateTotalFactory::getOverride()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setOverride

    boolean UserDateTotalFactory::setOverride($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getNote

    boolean|mixed UserDateTotalFactory::getNote()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setNote

    boolean UserDateTotalFactory::setNote($value)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $value **mixed**



### getName

    boolean|string UserDateTotalFactory::getName()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### getIsPartialShift

    boolean UserDateTotalFactory::getIsPartialShift()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setIsPartialShift

    boolean UserDateTotalFactory::setIsPartialShift($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnableCalcSystemTotalTime

    boolean UserDateTotalFactory::getEnableCalcSystemTotalTime()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnableCalcSystemTotalTime

    boolean UserDateTotalFactory::setEnableCalcSystemTotalTime($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnableCalcWeeklySystemTotalTime

    boolean UserDateTotalFactory::getEnableCalcWeeklySystemTotalTime()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnableCalcWeeklySystemTotalTime

    boolean UserDateTotalFactory::setEnableCalcWeeklySystemTotalTime($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnableCalcException

    boolean UserDateTotalFactory::getEnableCalcException()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnableCalcException

    boolean UserDateTotalFactory::setEnableCalcException($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnablePreMatureException

    boolean UserDateTotalFactory::getEnablePreMatureException()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnablePreMatureException

    boolean UserDateTotalFactory::setEnablePreMatureException($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnableCalcAccrualPolicy

    boolean UserDateTotalFactory::getEnableCalcAccrualPolicy()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnableCalcAccrualPolicy

    boolean UserDateTotalFactory::setEnableCalcAccrualPolicy($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnableCalcFutureWeek

    boolean UserDateTotalFactory::getEnableCalcFutureWeek()





* Visibility: **public**
* This method is **static**.
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnableCalcFutureWeek

    boolean UserDateTotalFactory::setEnableCalcFutureWeek($bool)





* Visibility: **public**
* This method is **static**.
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnableTimeSheetVerificationCheck

    boolean UserDateTotalFactory::getEnableTimeSheetVerificationCheck()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnableTimeSheetVerificationCheck

    boolean UserDateTotalFactory::setEnableTimeSheetVerificationCheck($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### getEnableCalculatePolicy

    boolean UserDateTotalFactory::getEnableCalculatePolicy()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### setEnableCalculatePolicy

    boolean UserDateTotalFactory::setEnableCalculatePolicy($bool)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $bool **mixed**



### calcSystemTotalTime

    boolean UserDateTotalFactory::calcSystemTotalTime()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### calcWeeklySystemTotalTime

    boolean UserDateTotalFactory::calcWeeklySystemTotalTime()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### reCalculateDay

    boolean UserDateTotalFactory::reCalculateDay(object $user_obj, integer $date_stamps, boolean $enable_exception, boolean $enable_premature_exceptions, boolean $enable_future_exceptions, boolean $enable_holidays)





* Visibility: **public**
* This method is **static**.
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $user_obj **object**
* $date_stamps **integer** - EPOCH
* $enable_exception **boolean**
* $enable_premature_exceptions **boolean**
* $enable_future_exceptions **boolean**
* $enable_holidays **boolean**



### Validate

    boolean UserDateTotalFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean UserDateTotalFactory::preSave()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### postSave

    boolean UserDateTotalFactory::postSave()





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)




### sortAccumulatedTimeByOrder

    integer UserDateTotalFactory::sortAccumulatedTimeByOrder($a, $b)





* Visibility: **public**
* This method is **static**.
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $a **mixed**
* $b **mixed**



### calcAccumulatedTime

    array|boolean UserDateTotalFactory::calcAccumulatedTime($data, boolean $include_daily_totals)





* Visibility: **public**
* This method is **static**.
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $data **mixed**
* $include_daily_totals **boolean**



### setObjectFromArray

    boolean UserDateTotalFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array UserDateTotalFactory::getObjectAsArray(null $include_columns, boolean $permission_children_ids)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


#### Arguments
* $include_columns **null**
* $permission_children_ids **boolean**



### addLog

    boolean UserDateTotalFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [UserDateTotalFactory](UserDateTotalFactory)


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



