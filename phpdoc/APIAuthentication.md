APIAuthentication
===============






* Class name: APIAuthentication
* Namespace: 
* Parent class: [APIFactory](APIFactory)





Properties
----------


### $main_class

    protected mixed $main_class = 'Authentication'





* Visibility: **protected**


### $data

    public mixed $data = array()





* Visibility: **public**


### $main_class_obj

    protected mixed $main_class_obj = NULL





* Visibility: **protected**


### $AMF_message_id

    protected mixed $AMF_message_id = NULL





* Visibility: **protected**


### $pager_obj

    protected mixed $pager_obj = NULL





* Visibility: **protected**


### $current_company

    protected mixed $current_company = NULL





* Visibility: **protected**


### $current_user

    protected mixed $current_user = NULL





* Visibility: **protected**


### $current_user_prefs

    protected mixed $current_user_prefs = NULL





* Visibility: **protected**


### $permission

    protected mixed $permission = NULL





* Visibility: **protected**


### $progress_bar_obj

    protected mixed $progress_bar_obj = NULL





* Visibility: **protected**


Methods
-------


### __construct

    mixed APIFactory::__construct()

APIFactory constructor.



* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### PunchLogin

    array APIAuthentication::PunchLogin(null $user_name, null $password)





* Visibility: **public**


#### Arguments
* $user_name **null**
* $password **null**



### Login

    array|null APIAuthentication::Login(null $user_name, null $password, string $type)

Default username=NULL to prevent argument warnings messages if its not passed from the API.



* Visibility: **public**


#### Arguments
* $user_name **null**
* $password **null**
* $type **string**



### newSession

    array|boolean APIAuthentication::newSession(string $user_id, string $client_id, null $ip_address)





* Visibility: **public**


#### Arguments
* $user_id **string** - UUID
* $client_id **string** - UUID
* $ip_address **null**



### switchUser

    boolean APIAuthentication::switchUser(string $user_id)

Accepts user_id or user_name.



* Visibility: **public**


#### Arguments
* $user_id **string** - UUID



### Logout

    boolean APIAuthentication::Logout()





* Visibility: **public**




### getSessionIdle

    integer APIAuthentication::getSessionIdle()





* Visibility: **public**




### isLoggedIn

    boolean APIAuthentication::isLoggedIn(boolean $touch_updated_date, string $type)





* Visibility: **public**


#### Arguments
* $touch_updated_date **boolean**
* $type **string**



### getCurrentUserName

    array APIAuthentication::getCurrentUserName()





* Visibility: **public**




### getCurrentUser

    array APIAuthentication::getCurrentUser()





* Visibility: **public**




### getCurrentCompany

    array APIAuthentication::getCurrentCompany()





* Visibility: **public**




### getCurrentUserPreference

    array APIAuthentication::getCurrentUserPreference()





* Visibility: **public**




### getProduction

    boolean APIAuthentication::getProduction()





* Visibility: **public**




### getApplicationName

    string APIAuthentication::getApplicationName()





* Visibility: **public**




### getApplicationVersion

    string APIAuthentication::getApplicationVersion()





* Visibility: **public**




### getApplicationVersionDate

    integer APIAuthentication::getApplicationVersionDate()





* Visibility: **public**




### getApplicationBuild

    string APIAuthentication::getApplicationBuild()





* Visibility: **public**




### getOrganizationName

    string APIAuthentication::getOrganizationName()





* Visibility: **public**




### getOrganizationURL

    string APIAuthentication::getOrganizationURL()





* Visibility: **public**




### isApplicationBranded

    boolean APIAuthentication::isApplicationBranded()





* Visibility: **public**




### isPoweredByLogoEnabled

    boolean APIAuthentication::isPoweredByLogoEnabled()





* Visibility: **public**




### isAnalyticsEnabled

    boolean APIAuthentication::isAnalyticsEnabled()





* Visibility: **public**




### getAnalyticsTrackingCode

    string APIAuthentication::getAnalyticsTrackingCode()





* Visibility: **public**




### getTTProductEdition

    integer|string APIAuthentication::getTTProductEdition(boolean $name)





* Visibility: **public**


#### Arguments
* $name **boolean**



### getDeploymentOnDemand

    boolean APIAuthentication::getDeploymentOnDemand()





* Visibility: **public**




### getRegistrationKey

    boolean APIAuthentication::getRegistrationKey()





* Visibility: **public**




### getLocale

    null APIAuthentication::getLocale(null $language, null $country)





* Visibility: **public**


#### Arguments
* $language **null**
* $country **null**



### getSystemLoad

    integer|mixed APIAuthentication::getSystemLoad()





* Visibility: **public**




### getHTTPHost

    mixed APIAuthentication::getHTTPHost()





* Visibility: **public**




### getCompanyName

    boolean APIAuthentication::getCompanyName()





* Visibility: **public**




### getPreLoginData

    array APIAuthentication::getPreLoginData(null $api)





* Visibility: **public**


#### Arguments
* $api **null**



### sendErrorReport

    string APIAuthentication::sendErrorReport(null $data, null $screenshot)

Function that HTML5 interface can call when an irrecoverable error or uncaught exception is triggered.



* Visibility: **public**


#### Arguments
* $data **null**
* $screenshot **null**



### resetPassword

    array APIAuthentication::resetPassword($email)





* Visibility: **public**


#### Arguments
* $email **mixed**



### passwordReset

    array APIAuthentication::passwordReset($key, $password, $password2)

Reset the password if users forgotten their password



* Visibility: **public**


#### Arguments
* $key **mixed**
* $password **mixed**
* $password2 **mixed**



### Ping

    boolean APIAuthentication::Ping()

Ping function is also in APIMisc for when the session timesout is valid.

Ping no longer can tell if the session is timed-out, must use "isLoggedIn(FALSE)" instead.

* Visibility: **public**




### getProtocolVersion

    integer APIFactory::getProtocolVersion()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### getAMFMessageID

    boolean|null APIFactory::getAMFMessageID()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### setAMFMessageID

    boolean APIFactory::setAMFMessageID(string $id)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $id **string** - UUID



### getCurrentCompanyObject

    boolean|\CompanyFactory APIFactory::getCurrentCompanyObject()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### getCurrentUserObject

    boolean|\UserFactory APIFactory::getCurrentUserObject()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### getCurrentUserPreferenceObject

    boolean|\UserPreferenceFactory APIFactory::getCurrentUserPreferenceObject()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### getPermissionObject

    boolean|null|\Permission APIFactory::getPermissionObject()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### getProgressBarObject

    null|\ProgressBar APIFactory::getProgressBarObject()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### setPagerObject

    boolean APIFactory::setPagerObject(object $lf)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $lf **object**



### getPagerData

    array|boolean APIFactory::getPagerData()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### setMainClassObject

    boolean APIFactory::setMainClassObject(object $obj)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $obj **object**



### getMainClassObject

    string APIFactory::getMainClassObject()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### initializeFilterAndPager

    array|boolean APIFactory::initializeFilterAndPager(array $data, boolean $disable_paging)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $data **array**
* $disable_paging **boolean**



### handlePermissionFilterColumns

    array|null APIFactory::handlePermissionFilterColumns(array $filter_columns, array $allowed_columns)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $filter_columns **array**
* $allowed_columns **array**



### convertToSingleRecord

    mixed APIFactory::convertToSingleRecord(array $data)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $data **array**



### convertToMultipleRecords

    array APIFactory::convertToMultipleRecords(array $data)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $data **array**



### exportRecords

    array|boolean APIFactory::exportRecords(string $format, string $file_name, array $result, array $filter_columns)

downloaded a result_set as a csv.



* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $format **string**
* $file_name **string**
* $result **array**
* $filter_columns **array**



### getNextInsertID

    string APIFactory::getNextInsertID()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### getPermissionChildren

    array APIFactory::getPermissionChildren()





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)




### returnHandler

    array|boolean APIFactory::returnHandler(boolean $retval, boolean $code, boolean $description, boolean $details, boolean $validator_stats, boolean $user_generic_status_batch_id, boolean $request_data)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $retval **boolean**
* $code **boolean**
* $description **boolean**
* $details **boolean**
* $validator_stats **boolean**
* $user_generic_status_batch_id **boolean**
* $request_data **boolean**



### stripReturnHandler

    mixed APIFactory::stripReturnHandler(mixed $retarr)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $retarr **mixed**



### getOptions

    array|boolean APIFactory::getOptions(boolean $name, string|integer $parent)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $name **boolean**
* $parent **string|integer**



### getVariableToFunctionMap

    array APIFactory::getVariableToFunctionMap(string $name, string|integer $parent)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $name **string**
* $parent **string|integer**



### convertAPIReturnHandlerToValidatorObject

    boolean|\Validator APIFactory::convertAPIReturnHandlerToValidatorObject($api_retarr, boolean $validator_obj)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $api_retarr **mixed**
* $validator_obj **boolean**



### setValidationArray

    array|boolean APIFactory::setValidationArray(string $primary_validator, string $secondary_validator, boolean $tertiary_validator)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $primary_validator **string** - UUID
* $secondary_validator **string** - UUID
* $tertiary_validator **boolean**



### handleRecordValidationResults

    array APIFactory::handleRecordValidationResults(object|boolean $validator, array $validator_stats, integer $key, array|boolean $save_result)





* Visibility: **public**
* This method is defined by [APIFactory](APIFactory)


#### Arguments
* $validator **object|boolean**
* $validator_stats **array**
* $key **integer**
* $save_result **array|boolean**


