PaymentServices
===============






* Class name: PaymentServices
* Namespace: 





Properties
----------


### $url

    protected mixed $url = APPLICATION_URL . '/paymentservices'





* Visibility: **protected**


### $user_name

    protected mixed $user_name = NULL





* Visibility: **protected**


### $password

    protected mixed $password = NULL





* Visibility: **protected**


Methods
-------


### __construct

    mixed PaymentServices::__construct(string $user_name, string $password)

Constructor.



* Visibility: **public**


#### Arguments
* $user_name **string**
* $password **string**



### convertRemittanceSourceAccountObjectToBankAccountArray

    array PaymentServices::convertRemittanceSourceAccountObjectToBankAccountArray($rs_obj)

Converts a remittance source account object to a remittance bank account array for uploading.



* Visibility: **public**


#### Arguments
* $rs_obj **mixed**



### convertRemittanceAgencyEventObjectToAgencyAuthorizationArray

    array PaymentServices::convertRemittanceAgencyEventObjectToAgencyAuthorizationArray($rae_obj)

Converts a remittance agency object to a agency authorization array for uploading.



* Visibility: **public**


#### Arguments
* $rae_obj **mixed**



### convertRemittanceDestinationAccountObjectToBankAccountArray

    array PaymentServices::convertRemittanceDestinationAccountObjectToBankAccountArray($rd_obj, $rs_obj, $u_obj)

Converts a remittance destination account to a remittance bank account array for uploading.



* Visibility: **public**


#### Arguments
* $rd_obj **mixed**
* $rs_obj **mixed**
* $u_obj **mixed**



### generateBatchID

    mixed PaymentServices::generateBatchID($end_date, $run_id)





* Visibility: **public**


#### Arguments
* $end_date **mixed**
* $run_id **mixed**



### convertPayStubTransactionObjectToTransactionArray

    array PaymentServices::convertPayStubTransactionObjectToTransactionArray($pst_obj, $ps_obj, $rs_obj, $uf_obj, $confirmation_number, $batch_id)

Converts Pay Stub Transaction objects to a remittance transaction array for uploading.



* Visibility: **public**


#### Arguments
* $pst_obj **mixed**
* $ps_obj **mixed**
* $rs_obj **mixed**
* $uf_obj **mixed**
* $confirmation_number **mixed**
* $batch_id **mixed**



### convertLegalEntityObjectToOrganizationArray

    array PaymentServices::convertLegalEntityObjectToOrganizationArray($le_obj)

Converts a legal entity object to a remittance organization array for uploading.



* Visibility: **public**


#### Arguments
* $le_obj **mixed**



### convertUserObjectToUserArray

    array PaymentServices::convertUserObjectToUserArray($u_obj, $remote_organization_id)

Converts a user object to a remittance user array for uploading.



* Visibility: **public**


#### Arguments
* $u_obj **mixed**
* $remote_organization_id **mixed**



### convertReportPaymentServicesDataToAgencyReportArray

    array PaymentServices::convertReportPaymentServicesDataToAgencyReportArray(array $report_data, object $prae_obj, object $pra_obj, object $rs_obj, object $pra_user_obj)

Converts getPaymentServicesData() results to an AgencyReport array for uploading.



* Visibility: **public**


#### Arguments
* $report_data **array**
* $prae_obj **object**
* $pra_obj **object**
* $rs_obj **object**
* $pra_user_obj **object**



### convertROEToAgencyReportArray

    array PaymentServices::convertROEToAgencyReportArray($form_obj, $report_data, $rae_obj, $ra_obj, $remote_id, $batch_id)

Converts ROE objects to a agency report array for uploading.



* Visibility: **public**


#### Arguments
* $form_obj **mixed**
* $report_data **mixed**
* $rae_obj **mixed**
* $ra_obj **mixed**
* $remote_id **mixed**
* $batch_id **mixed**



### convertT4ToAgencyReportArray

    array PaymentServices::convertT4ToAgencyReportArray($form_obj, $report_data, $rae_obj, $ra_obj, $remote_id, $batch_id)

Converts T4 objects to a agency report array for uploading.



* Visibility: **public**


#### Arguments
* $form_obj **mixed**
* $report_data **mixed**
* $rae_obj **mixed**
* $ra_obj **mixed**
* $remote_id **mixed**
* $batch_id **mixed**



### setOrganization

    boolean PaymentServices::setOrganization($rows)

Uploads organization data to PaymentServices.



* Visibility: **public**


#### Arguments
* $rows **mixed**



### setUser

    boolean PaymentServices::setUser($rows)

Uploads organization data to PaymentServices.



* Visibility: **public**


#### Arguments
* $rows **mixed**



### createNewOrganization

    mixed PaymentServices::createNewOrganization($row)





* Visibility: **public**


#### Arguments
* $row **mixed**



### createNewUser

    mixed PaymentServices::createNewUser($row)





* Visibility: **public**


#### Arguments
* $row **mixed**



### validateBankAccount

    boolean PaymentServices::validateBankAccount($row)

Deep validation of bank account.



* Visibility: **public**


#### Arguments
* $row **mixed**



### setRemittanceSourceAccount

    boolean PaymentServices::setRemittanceSourceAccount($rows)

Updates the remote remittance bank account information.



* Visibility: **public**


#### Arguments
* $rows **mixed**



### setAgencyAuthorization

    boolean PaymentServices::setAgencyAuthorization($rows)

Updates the remote remittance agency information.



* Visibility: **public**


#### Arguments
* $rows **mixed**



### setAgencyReport

    boolean PaymentServices::setAgencyReport($rows)

Uploads Agency Report for processing through PaymentServices.



* Visibility: **public**


#### Arguments
* $rows **mixed**



### setPayStubTransaction

    boolean PaymentServices::setPayStubTransaction($rows)

Uploads Pay Stub transactions for processing through PaymentServices.



* Visibility: **public**


#### Arguments
* $rows **mixed**



### getAccountStatementReport

    mixed PaymentServices::getAccountStatementReport($start_date, $end_date)





* Visibility: **public**


#### Arguments
* $start_date **mixed**
* $end_date **mixed**



### ping

    mixed PaymentServices::ping()





* Visibility: **public**



