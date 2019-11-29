ScheduleListFactory
===============






* Class name: ScheduleListFactory
* Namespace: 
* Parent class: [ScheduleFactory](ScheduleFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'schedule'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'schedule_id_seq'





* Visibility: **protected**


### $user_date_obj

    protected mixed $user_date_obj = NULL





* Visibility: **protected**


### $schedule_policy_obj

    protected mixed $schedule_policy_obj = NULL





* Visibility: **protected**


### $absence_policy_obj

    protected mixed $absence_policy_obj = NULL





* Visibility: **protected**


### $branch_obj

    protected mixed $branch_obj = NULL





* Visibility: **protected**


### $department_obj

    protected mixed $department_obj = NULL





* Visibility: **protected**


### $pay_period_obj

    protected mixed $pay_period_obj = NULL





* Visibility: **protected**


### $pay_period_schedule_obj

    protected mixed $pay_period_schedule_obj = NULL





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

    \ScheduleListFactory ScheduleListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\ScheduleListFactory ScheduleListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyID

    boolean|\ScheduleListFactory ScheduleListFactory::getByCompanyID(string $company_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    boolean|\ScheduleListFactory ScheduleListFactory::getByIdAndCompanyId(string $id, string $company_id)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID



### getByCompanyIDAndId

    boolean|\ScheduleListFactory ScheduleListFactory::getByCompanyIDAndId(string $company_id, string $id)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID



### getByUserIdAndDateStamp

    boolean|\ScheduleListFactory ScheduleListFactory::getByUserIdAndDateStamp(string $user_id, integer $date_stamp, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndDateStampAndStatus

    boolean|\ScheduleListFactory ScheduleListFactory::getByUserIdAndDateStampAndStatus(string $user_id, integer $date_stamp, integer $status_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH
* $status_id **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndStartDateAndEndDate

    boolean|\ScheduleListFactory ScheduleListFactory::getByUserIdAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getWeekWorkTimeSumByUserIDAndEpochAndStartWeekEpoch

    boolean|integer ScheduleListFactory::getWeekWorkTimeSumByUserIDAndEpochAndStartWeekEpoch(string $user_id, integer $epoch, integer $week_start_epoch)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $epoch **integer** - EPOCH
* $week_start_epoch **integer** - EPOCH



### getByUserIdAndTypeAndDirectionFromDate

    boolean|\ScheduleListFactory ScheduleListFactory::getByUserIdAndTypeAndDirectionFromDate(string $user_id, integer $type_id, $direction, integer $date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $type_id **integer**
* $direction **mixed**
* $date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getConflictingByCompanyIdAndUserIdAndStartDateAndEndDate

    boolean|\ScheduleListFactory ScheduleListFactory::getConflictingByCompanyIdAndUserIdAndStartDateAndEndDate(string $company_id, string $user_id, integer $start_date, integer $end_date, string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getScheduleObjectByUserIdAndEpoch

    boolean|mixed ScheduleListFactory::getScheduleObjectByUserIdAndEpoch(string $user_id, integer $epoch)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $epoch **integer** - EPOCH



### getConflictingOpenShiftSchedule

    boolean|\ScheduleListFactory ScheduleListFactory::getConflictingOpenShiftSchedule(string $company_id, $start_time, $end_time, string $branch_id, string $department_id, string $job_id, string $job_item_id, integer $replaced_id, integer $limit, integer $page, array $where, array $order)

Find all *committed* open shifts that conflict, so they can be entered in the replaced_id field.



* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $start_time **mixed**
* $end_time **mixed**
* $branch_id **string** - UUID
* $department_id **string** - UUID
* $job_id **string** - UUID
* $job_item_id **string** - UUID
* $replaced_id **integer**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getOverriddenOpenShiftRecurringSchedules

    array|boolean ScheduleListFactory::getOverriddenOpenShiftRecurringSchedules(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)

Returning RecurringScheduleIDs that have already been overridden by a committed shift, so we can exclude them from subsequent queries like getSearchByCompanyIdAndArrayCriteria()



* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getSearchByCompanyIdAndArrayCriteria

    boolean|\ScheduleListFactory ScheduleListFactory::getSearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\ScheduleListFactory ScheduleListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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

    boolean ScheduleFactory::getUserObject()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getPayPeriodObject

    boolean ScheduleFactory::getPayPeriodObject()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getSchedulePolicyObject

    boolean ScheduleFactory::getSchedulePolicyObject()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getAbsencePolicyObject

    boolean ScheduleFactory::getAbsencePolicyObject()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getBranchObject

    boolean ScheduleFactory::getBranchObject()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getDepartmentObject

    boolean ScheduleFactory::getDepartmentObject()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getPayPeriodScheduleObject

    boolean|null ScheduleFactory::getPayPeriodScheduleObject()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getCompany

    boolean|mixed ScheduleFactory::getCompany()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setCompany

    boolean ScheduleFactory::setCompany(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getUser

    boolean|mixed ScheduleFactory::getUser()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setUser

    boolean ScheduleFactory::setUser(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getPayPeriod

    boolean|mixed ScheduleFactory::getPayPeriod()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setPayPeriod

    boolean ScheduleFactory::setPayPeriod(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getReplacedId

    boolean|mixed ScheduleFactory::getReplacedId()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setReplacedId

    boolean ScheduleFactory::setReplacedId(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getDateStamp

    boolean|integer ScheduleFactory::getDateStamp(boolean $raw)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $raw **boolean**



### setDateStamp

    boolean ScheduleFactory::setDateStamp(integer $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **integer** - EPOCH



### findUserDate

    boolean ScheduleFactory::findUserDate()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getStatus

    boolean|integer ScheduleFactory::getStatus()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setStatus

    boolean ScheduleFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### getStartTime

    boolean|integer ScheduleFactory::getStartTime(boolean $raw)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $raw **boolean**



### setStartTime

    boolean ScheduleFactory::setStartTime(integer $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **integer** - EPOCH



### getEndTime

    boolean|integer ScheduleFactory::getEndTime(boolean $raw)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $raw **boolean**



### setEndTime

    boolean ScheduleFactory::setEndTime(integer $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **integer** - EPOCH



### getMealPolicyDeductTime

    integer ScheduleFactory::getMealPolicyDeductTime($day_total_time, boolean $filter_type_id)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $day_total_time **mixed**
* $filter_type_id **boolean**



### getBreakPolicyDeductTime

    integer ScheduleFactory::getBreakPolicyDeductTime($day_total_time, boolean $filter_type_id)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $day_total_time **mixed**
* $filter_type_id **boolean**



### calcRawTotalTime

    boolean|integer ScheduleFactory::calcRawTotalTime()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### calcTotalTime

    boolean|integer ScheduleFactory::calcTotalTime()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### getTotalTime

    boolean|integer ScheduleFactory::getTotalTime()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setTotalTime

    boolean ScheduleFactory::setTotalTime($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### getSchedulePolicyID

    boolean|mixed ScheduleFactory::getSchedulePolicyID()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setSchedulePolicyID

    boolean ScheduleFactory::setSchedulePolicyID(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getAbsencePolicyID

    boolean|mixed ScheduleFactory::getAbsencePolicyID()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setAbsencePolicyID

    boolean ScheduleFactory::setAbsencePolicyID(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getBranch

    boolean|mixed ScheduleFactory::getBranch()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setBranch

    boolean ScheduleFactory::setBranch(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getDepartment

    boolean|mixed ScheduleFactory::getDepartment()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setDepartment

    boolean ScheduleFactory::setDepartment(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getJob

    boolean|mixed ScheduleFactory::getJob()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setJob

    boolean ScheduleFactory::setJob(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getJobItem

    boolean|mixed ScheduleFactory::getJobItem()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setJobItem

    boolean ScheduleFactory::setJobItem(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getRecurringScheduleTemplateControl

    boolean|mixed ScheduleFactory::getRecurringScheduleTemplateControl()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setRecurringScheduleTemplateControl

    boolean ScheduleFactory::setRecurringScheduleTemplateControl(string $value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **string** - UUID



### getNote

    boolean|mixed ScheduleFactory::getNote()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setNote

    boolean ScheduleFactory::setNote($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### getOtherID1

    boolean ScheduleFactory::getOtherID1()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setOtherID1

    boolean ScheduleFactory::setOtherID1($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### getOtherID2

    boolean ScheduleFactory::getOtherID2()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setOtherID2

    boolean ScheduleFactory::setOtherID2($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### getOtherID3

    boolean ScheduleFactory::getOtherID3()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setOtherID3

    boolean ScheduleFactory::setOtherID3($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### getOtherID4

    boolean ScheduleFactory::getOtherID4()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setOtherID4

    boolean ScheduleFactory::setOtherID4($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### getOtherID5

    boolean ScheduleFactory::getOtherID5()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setOtherID5

    boolean ScheduleFactory::setOtherID5($value)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $value **mixed**



### inScheduleDifference

    boolean|integer ScheduleFactory::inScheduleDifference(integer $epoch, boolean $status_id)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH
* $status_id **boolean**



### inSchedule

    boolean ScheduleFactory::inSchedule(integer $epoch)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH



### getStartStopWindow

    integer ScheduleFactory::getStartStopWindow()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### inStartWindow

    boolean ScheduleFactory::inStartWindow(integer $epoch)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH



### inStopWindow

    boolean ScheduleFactory::inStopWindow(integer $epoch)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $epoch **integer** - EPOCH



### mergeScheduleArray

    mixed ScheduleFactory::mergeScheduleArray($schedule_shifts, $recurring_schedule_shifts)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $schedule_shifts **mixed**
* $recurring_schedule_shifts **mixed**



### getScheduleArray

    array|boolean ScheduleFactory::getScheduleArray($filter_data)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $filter_data **mixed**



### getEnableReCalculateDay

    boolean ScheduleFactory::getEnableReCalculateDay()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setEnableReCalculateDay

    boolean ScheduleFactory::setEnableReCalculateDay($bool)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $bool **mixed**



### getEnableOverwrite

    boolean ScheduleFactory::getEnableOverwrite()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setEnableOverwrite

    boolean ScheduleFactory::setEnableOverwrite($bool)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $bool **mixed**



### getEnableTimeSheetVerificationCheck

    boolean ScheduleFactory::getEnableTimeSheetVerificationCheck()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setEnableTimeSheetVerificationCheck

    boolean ScheduleFactory::setEnableTimeSheetVerificationCheck($bool)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $bool **mixed**



### handleDayBoundary

    boolean ScheduleFactory::handleDayBoundary()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### isConflicting

    boolean ScheduleFactory::isConflicting()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### addPunchFromScheduleObject

    boolean ScheduleFactory::addPunchFromScheduleObject(object $rs_obj)





* Visibility: **public**
* This method is **static**.
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $rs_obj **object**



### Validate

    boolean ScheduleFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean ScheduleFactory::preSave()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### postSave

    boolean ScheduleFactory::postSave()





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)




### setObjectFromArray

    boolean ScheduleFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array ScheduleFactory::getObjectAsArray(null $include_columns, boolean $permission_children_ids)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


#### Arguments
* $include_columns **null**
* $permission_children_ids **boolean**



### addLog

    boolean ScheduleFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [ScheduleFactory](ScheduleFactory)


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



