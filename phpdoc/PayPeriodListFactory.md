PayPeriodListFactory
===============






* Class name: PayPeriodListFactory
* Namespace: 
* Parent class: [PayPeriodFactory](PayPeriodFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'pay_period'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'pay_period_id_seq'





* Visibility: **protected**


### $old_status_id

    protected mixed $old_status_id = NULL





* Visibility: **protected**


### $pay_period_schedule_obj

    public mixed $pay_period_schedule_obj = NULL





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

    \PayPeriodListFactory PayPeriodListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\PayPeriodListFactory PayPeriodListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdList

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByIdList(string $ids, array $where, array $order)





* Visibility: **public**


#### Arguments
* $ids **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdListArray

    array|boolean PayPeriodListFactory::getByIdListArray(string $ids, array $where, array $order, boolean $enable_names)





* Visibility: **public**


#### Arguments
* $ids **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )
* $enable_names **boolean**



### getArrayByListFactory

    array|boolean PayPeriodListFactory::getArrayByListFactory($lf, boolean $include_blank, boolean $sort_prefix)





* Visibility: **public**


#### Arguments
* $lf **mixed**
* $include_blank **boolean**
* $sort_prefix **boolean**



### getByPayPeriodScheduleId

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByPayPeriodScheduleId(string $id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyId(string $id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndStatus

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIdAndStatus(string $company_id, integer $status_ids, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $status_ids **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndStatusAndTransactionDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIdAndStatusAndTransactionDate(string $company_id, integer $status_ids, integer $transaction_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $status_ids **integer**
* $transaction_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByIdAndCompanyId(string $id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIdAndEndDate(string $company_id, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndTransactionDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIdAndTransactionDate(string $company_id, integer $transaction_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $transaction_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndTransactionStartDateAndTransactionEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIdAndTransactionStartDateAndTransactionEndDate(string $company_id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserId

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByUserId(string $user_id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndStartDateAndEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByUserIdAndStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndOverlapStartDateAndEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIdAndOverlapStartDateAndEndDate(string $company_id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndOverlapStartDateAndEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByUserIdAndOverlapStartDateAndEndDate(string $user_id, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByUserIdAndEndDate(string $user_id, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdAndTransactionDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByUserIdAndTransactionDate(string $user_id, integer $transaction_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $transaction_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getConflictingByPayPeriodScheduleIdAndStartDateAndEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getConflictingByPayPeriodScheduleIdAndStartDateAndEndDate(string $pay_period_schedule_id, integer $start_date, integer $end_date, string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $pay_period_schedule_id **string** - UUID
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPayPeriodScheduleIdAndStartTransactionDateAndEndTransactionDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByPayPeriodScheduleIdAndStartTransactionDateAndEndTransactionDate(string $id, integer $start_transaction_date, integer $end_transaction_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $start_transaction_date **integer** - EPOCH
* $end_transaction_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPayPeriodScheduleIdAndEndDateBefore

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByPayPeriodScheduleIdAndEndDateBefore(string $id, $end_date, $limit, $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $end_date **mixed**
* $limit **mixed**
* $page **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndPayPeriodScheduleIdAndStartTransactionDateAndEndTransactionDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIDAndPayPeriodScheduleIdAndStartTransactionDateAndEndTransactionDate(string $company_id, string $id, integer $start_transaction_date, integer $end_transaction_date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID
* $start_transaction_date **integer** - EPOCH
* $end_transaction_date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndPayPeriodScheduleIdAndStatusAndStartTransactionDateAndEndTransactionDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIDAndPayPeriodScheduleIdAndStatusAndStartTransactionDateAndEndTransactionDate(string $company_id, string $id, integer $status_id, integer $start_transaction_date, integer $end_transaction_date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID
* $status_id **integer**
* $start_transaction_date **integer** - EPOCH
* $end_transaction_date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIDAndPayPeriodScheduleIdAndAnyDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByCompanyIDAndPayPeriodScheduleIdAndAnyDate(string $company_id, string $id, integer $date, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID
* $date **integer** - EPOCH
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getThisPayPeriodByCompanyIdAndPayPeriodScheduleIdAndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getThisPayPeriodByCompanyIdAndPayPeriodScheduleIdAndDate(string $company_id, string $id, integer $date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID
* $date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getLastPayPeriodByCompanyIdAndPayPeriodScheduleIdAndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getLastPayPeriodByCompanyIdAndPayPeriodScheduleIdAndDate(string $company_id, string $id, integer $date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID
* $date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByPayPeriodScheduleIdAndTransactionDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByPayPeriodScheduleIdAndTransactionDate(string $id, integer $transaction_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $transaction_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getPreviousPayPeriodById

    boolean|\PayPeriodListFactory PayPeriodListFactory::getPreviousPayPeriodById(string $id)





* Visibility: **public**


#### Arguments
* $id **string** - UUID



### getByStatus

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByStatus($status, array $where, array $order)





* Visibility: **public**


#### Arguments
* $status **mixed**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdListAndNotStatus

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByUserIdListAndNotStatus(string $user_ids, integer $status_ids, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_ids **string** - UUID
* $status_ids **integer**
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByUserIdListAndNotStatusAndStartDateAndEndDate

    boolean|\PayPeriodListFactory PayPeriodListFactory::getByUserIdListAndNotStatusAndStartDateAndEndDate(string $user_ids, integer $status_ids, integer $start_date, integer $end_date, array $where, array $order)





* Visibility: **public**


#### Arguments
* $user_ids **string** - UUID
* $status_ids **integer**
* $start_date **integer** - EPOCH
* $end_date **integer** - EPOCH
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getFirstStartDateAndLastEndDateByPayPeriodScheduleId

    boolean PayPeriodListFactory::getFirstStartDateAndLastEndDateByPayPeriodScheduleId(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getYearsArrayByCompanyId

    array|boolean PayPeriodListFactory::getYearsArrayByCompanyId(string $company_id)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID



### getPayPeriodsWithPayStubsByCompanyId

    boolean|\PayPeriodListFactory PayPeriodListFactory::getPayPeriodsWithPayStubsByCompanyId(string $id, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyIdAndRemittanceAgencyIdAndTransactionDateAndPayPeriodSchedule

    $this|boolean PayPeriodListFactory::getByCompanyIdAndRemittanceAgencyIdAndTransactionDateAndPayPeriodSchedule($company_id, $id, null $transaction_date, $pay_period_schedule, null $limit, null $page, null $where, null $order)





* Visibility: **public**


#### Arguments
* $company_id **mixed**
* $id **mixed**
* $transaction_date **null**
* $pay_period_schedule **mixed**
* $limit **null**
* $page **null**
* $where **null**
* $order **null**



### getJSCalendarPayPeriodArray

    boolean|mixed PayPeriodListFactory::getJSCalendarPayPeriodArray(boolean $include_all_pay_period_schedules)

Get last 6mths worth of pay periods and prepare a JS array so they can be highlighted in the calendar.



* Visibility: **public**


#### Arguments
* $include_all_pay_period_schedules **boolean**



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\PayPeriodListFactory PayPeriodListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $filter_data **mixed**
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### findPayPeriod

    boolean PayPeriodListFactory::findPayPeriod(string $user_id, integer $date_stamp)





* Visibility: **public**
* This method is **static**.


#### Arguments
* $user_id **string** - UUID
* $date_stamp **integer** - EPOCH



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



### getPayPeriodScheduleObject

    boolean|null PayPeriodFactory::getPayPeriodScheduleObject()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getCompany

    mixed PayPeriodFactory::getCompany()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setCompany

    boolean PayPeriodFactory::setCompany(string $value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **string** - UUID



### getStatus

    boolean|integer PayPeriodFactory::getStatus()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setStatus

    boolean PayPeriodFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **mixed**



### getPayPeriodSchedule

    boolean|mixed PayPeriodFactory::getPayPeriodSchedule()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setPayPeriodSchedule

    boolean PayPeriodFactory::setPayPeriodSchedule(string $value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **string** - UUID



### isValidStartDate

    boolean PayPeriodFactory::isValidStartDate(integer $epoch)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $epoch **integer** - EPOCH



### isConflicting

    boolean PayPeriodFactory::isConflicting()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getPayPeriodDates

    array|boolean PayPeriodFactory::getPayPeriodDates(integer $filter_start_date, integer $filter_end_date, boolean $include_pay_period_id)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $filter_start_date **integer** - EPOCH
* $filter_end_date **integer** - EPOCH
* $include_pay_period_id **boolean**



### getStartDate

    boolean|integer PayPeriodFactory::getStartDate(boolean $raw)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $raw **boolean**



### setStartDate

    boolean PayPeriodFactory::setStartDate(integer $value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **integer** - EPOCH



### getEndDate

    boolean|integer PayPeriodFactory::getEndDate(boolean $raw)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $raw **boolean**



### setEndDate

    boolean PayPeriodFactory::setEndDate(integer $value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **integer** - EPOCH



### getTransactionDate

    boolean|integer PayPeriodFactory::getTransactionDate(boolean $raw)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $raw **boolean**



### setTransactionDate

    boolean PayPeriodFactory::setTransactionDate(integer $value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **integer** - EPOCH



### getPrimary

    boolean PayPeriodFactory::getPrimary()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setPrimary

    boolean PayPeriodFactory::setPrimary($value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **mixed**



### setPayStubStatus

    boolean PayPeriodFactory::setPayStubStatus($status, $dry_run)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $status **mixed**
* $dry_run **mixed**



### purgePayStubAmendments

    mixed PayPeriodFactory::purgePayStubAmendments()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getTainted

    boolean PayPeriodFactory::getTainted()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setTainted

    boolean PayPeriodFactory::setTainted($value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **mixed**



### getTaintedDate

    boolean|mixed PayPeriodFactory::getTaintedDate()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setTaintedDate

    boolean PayPeriodFactory::setTaintedDate(integer $value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **integer** - EPOCH



### getTaintedBy

    boolean|mixed PayPeriodFactory::getTaintedBy()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setTaintedBy

    boolean PayPeriodFactory::setTaintedBy(string $value)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $value **string** - UUID



### getTimeSheetVerifyType

    boolean PayPeriodFactory::getTimeSheetVerifyType()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getTimeSheetVerifyWindowStartDate

    boolean|integer PayPeriodFactory::getTimeSheetVerifyWindowStartDate()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getTimeSheetVerifyWindowEndDate

    boolean|integer PayPeriodFactory::getTimeSheetVerifyWindowEndDate()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getIsLocked

    boolean PayPeriodFactory::getIsLocked()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getName

    string PayPeriodFactory::getName(boolean $include_schedule_name)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $include_schedule_name **boolean**



### getEnableImportOrphanedData

    boolean PayPeriodFactory::getEnableImportOrphanedData()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setEnableImportOrphanedData

    boolean PayPeriodFactory::setEnableImportOrphanedData($bool)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $bool **mixed**



### getEnableImportData

    boolean PayPeriodFactory::getEnableImportData()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setEnableImportData

    boolean PayPeriodFactory::setEnableImportData($bool)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $bool **mixed**



### isPreviousPayPeriodClosed

    boolean PayPeriodFactory::isPreviousPayPeriodClosed()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### isFirstPayPeriodInYear

    boolean PayPeriodFactory::isFirstPayPeriodInYear()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### importOrphanedData

    boolean PayPeriodFactory::importOrphanedData()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### importData

    boolean PayPeriodFactory::importData(boolean $user_ids, boolean $pay_period_id)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $user_ids **boolean**
* $pay_period_id **boolean**



### deleteData

    boolean PayPeriodFactory::deleteData()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getPendingRequests

    boolean|integer PayPeriodFactory::getPendingRequests()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getExceptions

    array PayPeriodFactory::getExceptions()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getTotalPunches

    mixed PayPeriodFactory::getTotalPunches()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getTotalManualTimeSheets

    mixed PayPeriodFactory::getTotalManualTimeSheets()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getTotalAbsences

    mixed PayPeriodFactory::getTotalAbsences()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getTimeSheets

    array PayPeriodFactory::getTimeSheets()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getPayStubAmendments

    integer PayPeriodFactory::getPayStubAmendments()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getPayStubs

    mixed PayPeriodFactory::getPayStubs()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### getPayStubsOpen

    mixed PayPeriodFactory::getPayStubsOpen()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### Validate

    boolean PayPeriodFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean PayPeriodFactory::preSave()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### postSave

    boolean PayPeriodFactory::postSave()





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)




### setObjectFromArray

    boolean PayPeriodFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array PayPeriodFactory::getObjectAsArray(null $include_columns)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


#### Arguments
* $include_columns **null**



### addLog

    boolean PayPeriodFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [PayPeriodFactory](PayPeriodFactory)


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



