PurgeDatabase
===============

Class PurgeDatabase




* Class name: PurgeDatabase
* Namespace: 





Properties
----------


### $parent_table_column_map

    public mixed $parent_table_column_map = array('users' => 'user_id', 'report_schedule' => 'user_report_data_id')





* Visibility: **public**
* This property is **static**.


### $parent_table_map_array

    public mixed $parent_table_map_array = array('absence_policy' => array('company'), 'accrual' => array('users'), 'accrual_balance' => array('users', 'accrual_policy_account'), 'accrual_policy' => array('company'), 'accrual_policy_account' => array('company'), 'accrual_policy_milestone' => array('accrual_policy'), 'area_policy' => array('company'), 'area_policy_location' => array('area_policy'), 'branch' => array('company'), 'bread_crumb' => array('users'), 'break_policy' => array('company'), 'client' => array('company'), 'client_balance' => array('client'), 'client_contact' => array('client'), 'client_group' => array('company'), 'client_payment' => array('client'), 'legal_entity' => array('company'), 'remittance_source_account' => array('legal_entity'), 'remittance_destination_account' => array('users'), 'payroll_remittance_agency' => array('legal_entity'), 'payroll_remittance_agency_event' => array('payroll_remittance_agency'), 'company_deduction' => array('company'), 'company_deduction_pay_stub_entry_account' => array('company_deduction'), 'company_generic_map' => array('company'), 'company_user_count' => array('company'), 'contributing_pay_code_policy' => array('company'), 'contributing_shift_policy' => array('company'), 'currency' => array('company'), 'currency_rate' => array('currency'), 'department' => array('company'), 'department_branch' => array('branch', 'department'), 'department_branch_user' => array('users'), 'government_document' => array('users'), 'document' => array('company'), 'document_attachment' => array('document'), 'document_group' => array('company'), 'document_revision' => array('document'), 'exception' => array('exception_policy', 'users', 'punch', 'punch_control'), 'exception_policy' => array('exception_policy_control'), 'exception_policy_control' => array('company'), 'hierarchy_control' => array('company'), 'hierarchy_level' => array('hierarchy_control', 'users'), 'hierarchy_object_type' => array('hierarchy_control'), 'hierarchy_user' => array('hierarchy_control', 'users'), 'holiday_policy' => array('company'), 'holiday_policy_recurring_holiday' => array('holiday_policy', 'recurring_holiday'), 'holidays' => array('holiday_policy'), 'invoice' => array('client'), 'invoice_config' => array('company'), 'invoice_district' => array('company'), 'invoice_transaction' => array('client', 'product', 'invoice'), 'job' => array('company'), 'job_group' => array('company'), 'job_item' => array('company'), 'job_item_amendment' => array('job'), 'job_item_group' => array('company'), 'geo_fence' => array('company'), 'qualification' => array('company'), 'qualification_group' => array('company'), 'user_education' => array('users'), 'user_license' => array('users'), 'user_skill' => array('users'), 'user_language' => array('users'), 'user_membership' => array('users'), 'user_review_control' => array('users'), 'user_review' => array('user_review_control'), 'kpi' => array('company'), 'kpi_group' => array('company'), 'ethnic_group' => array('company'), 'user_contact' => array('users'), 'user_setting' => array('users'), 'company_setting' => array('company'), 'job_vacancy' => array('company'), 'job_applicant' => array('company'), 'job_application' => array('job_applicant', 'job_vacancy'), 'job_applicant_location' => array('job_applicant'), 'job_applicant_employment' => array('job_applicant'), 'job_applicant_reference' => array('job_applicant'), 'job_applicant_education' => array('job_applicant'), 'job_applicant_skill' => array('job_applicant'), 'job_applicant_language' => array('job_applicant'), 'job_applicant_membership' => array('job_applicant'), 'job_applicant_license' => array('job_applicant'), 'recruitment_portal_config' => array('company'), 'recruitment_portal_field_map' => array('company'), 'expense_policy' => array('company'), 'user_expense' => array('users', 'expense_policy'), 'meal_policy' => array('company'), 'message_recipient' => array('users', 'message_sender'), 'message_sender' => array('users', 'message_control'), 'other_field' => array('company'), 'over_time_policy' => array('company'), 'pay_code' => array('company'), 'pay_formula_policy' => array('company'), 'pay_period' => array('company', 'pay_period_schedule'), 'pay_period_schedule' => array('company'), 'pay_period_schedule_user' => array('pay_period_schedule', 'users'), 'pay_period_time_sheet_verify' => array('pay_period', 'users'), 'pay_stub' => array('pay_period', 'users'), 'pay_stub_amendment' => array('users'), 'pay_stub_entry' => array('pay_stub'), 'pay_stub_entry_account' => array('company'), 'pay_stub_transaction' => array('pay_stub'), 'pay_stub_entry_account_link' => array('company'), 'payment_gateway' => array('company'), 'payment_gateway_credit_card_type' => array('payment_gateway'), 'payment_gateway_currency' => array('payment_gateway'), 'permission' => array('permission_control'), 'permission_control' => array('company'), 'permission_user' => array('permission_control', 'users'), 'policy_group' => array('company'), 'policy_group_user' => array('policy_group', 'users'), 'premium_policy' => array('company'), 'premium_policy_branch' => array('premium_policy', 'branch'), 'premium_policy_department' => array('premium_policy', 'department'), 'premium_policy_job' => array('premium_policy', 'job'), 'premium_policy_job_group' => array('premium_policy', 'job_group'), 'premium_policy_job_item' => array('premium_policy', 'job_item'), 'premium_policy_job_item_group' => array('premium_policy', 'job_item_group'), 'product' => array('company'), 'product_group' => array('company'), 'product_price' => array('product'), 'punch' => array('punch_control'), 'punch_control' => array('users'), 'recurring_holiday' => array('company'), 'recurring_ps_amendment' => array('company'), 'recurring_ps_amendment_user' => array('recurring_ps_amendment', 'users'), 'recurring_schedule_control' => array('company'), 'recurring_schedule_template' => array('recurring_schedule_template_control'), 'recurring_schedule_template_control' => array('company'), 'recurring_schedule_user' => array('recurring_schedule_control', 'users'), 'recurring_schedule' => array('recurring_schedule_control', 'users', 'company'), 'regular_time_policy' => array('company'), 'report_schedule' => array('user_report_data'), 'request' => array('users'), 'request_schedule' => array('request'), 'roe' => array('users'), 'round_interval_policy' => array('company'), 'schedule' => array('users', 'company'), 'schedule_policy' => array('company'), 'shipping_policy' => array('company'), 'shipping_policy_object' => array('shipping_policy'), 'shipping_table_rate' => array('shipping_policy'), 'station' => array('company'), 'station_branch' => array('station', 'branch'), 'station_department' => array('station', 'department'), 'station_exclude_user' => array('station', 'users'), 'station_include_user' => array('station', 'users'), 'station_user' => array('station', 'users'), 'station_user_group' => array('station'), 'system_log' => array('users'), 'system_log_detail' => array('system_log'), 'tax_policy' => array('company'), 'tax_policy_object' => array('tax_policy'), 'user_date_total' => array('users'), 'user_deduction' => array('users', 'company_deduction'), 'user_default' => array('company'), 'user_default_company_deduction' => array('user_default', 'company_deduction'), 'user_generic_status' => array('users'), 'user_group' => array('company'), 'user_identification' => array('users'), 'user_preference' => array('users'), 'report_custom_column' => array('company'), 'user_title' => array('company'), 'user_wage' => array('users'), 'users' => array('company'), 'wage_group' => array('company'))





* Visibility: **public**
* This property is **static**.


Methods
-------


### Execute

    boolean PurgeDatabase::Execute()





* Visibility: **public**
* This method is **static**.




### getParentTableMap

    mixed PurgeDatabase::getParentTableMap()





* Visibility: **public**
* This method is **static**.



