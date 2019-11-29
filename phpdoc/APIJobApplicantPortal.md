APIJobApplicantPortal
===============






* Class name: APIJobApplicantPortal
* Namespace: 
* Parent class: [APIFactory](APIFactory)





Properties
----------


### $job_applicant_class_obj

    protected mixed $job_applicant_class_obj = NULL





* Visibility: **protected**


### $job_applicant_education_class_obj

    protected mixed $job_applicant_education_class_obj = NULL





* Visibility: **protected**


### $job_applicant_employment_class_obj

    protected mixed $job_applicant_employment_class_obj = NULL





* Visibility: **protected**


### $job_applicant_language_class_obj

    protected mixed $job_applicant_language_class_obj = NULL





* Visibility: **protected**


### $job_applicant_license_class_obj

    protected mixed $job_applicant_license_class_obj = NULL





* Visibility: **protected**


### $job_applicant_location_class_obj

    protected mixed $job_applicant_location_class_obj = NULL





* Visibility: **protected**


### $job_applicant_membership_class_obj

    protected mixed $job_applicant_membership_class_obj = NULL





* Visibility: **protected**


### $job_applicant_reference_class_obj

    protected mixed $job_applicant_reference_class_obj = NULL





* Visibility: **protected**


### $job_applicant_skill_class_obj

    protected mixed $job_applicant_skill_class_obj = NULL





* Visibility: **protected**


### $job_application_class_obj

    protected mixed $job_application_class_obj = NULL





* Visibility: **protected**


### $document_class_obj

    protected mixed $document_class_obj = NULL





* Visibility: **protected**


### $recruitment_portal_config_class_obj

    protected mixed $recruitment_portal_config_class_obj = NULL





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




### getJobApplicantOptions

    mixed APIJobApplicantPortal::getJobApplicantOptions($name, $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **mixed**



### getJobApplicant

    array APIJobApplicantPortal::getJobApplicant(array $data, boolean $disable_paging)

Get job applicant data for one or more job applicant.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### setJobApplicant

    array APIJobApplicantPortal::setJobApplicant(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant data for one or more job applicant.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant data
* $validate_only **boolean**
* $ignore_warning **boolean**



### validateJobApplicant

    array APIJobApplicantPortal::validateJobApplicant(array $data)

Validate job applicant data for one or more job applicant.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant data



### calcExperience

    array|boolean APIJobApplicantPortal::calcExperience(integer $first_used_date, integer $last_used_date)





* Visibility: **public**


#### Arguments
* $first_used_date **integer** - EPOCH
* $last_used_date **integer** - EPOCH



### getJobApplicantEducationOptions

    boolean APIJobApplicantPortal::getJobApplicantEducationOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantEducationDefaultData

    array APIJobApplicantPortal::getJobApplicantEducationDefaultData()

Get default job applicant education data for creating new .



* Visibility: **public**




### getJobApplicantEducation

    array APIJobApplicantPortal::getJobApplicantEducation(array $data, boolean $disable_paging)

Get job applicant education data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantEducation

    array APIJobApplicantPortal::validateJobApplicantEducation(array $data)

Validate job applicant education data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant education data



### setJobApplicantEducation

    array APIJobApplicantPortal::setJobApplicantEducation(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant education data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant education data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantEducation

    array APIJobApplicantPortal::deleteJobApplicantEducation(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant education data



### getJobApplicantEmploymentOptions

    boolean APIJobApplicantPortal::getJobApplicantEmploymentOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantEmploymentDefaultData

    array APIJobApplicantPortal::getJobApplicantEmploymentDefaultData()

Get default job applicant Employment data.



* Visibility: **public**




### getJobApplicantEmployment

    array APIJobApplicantPortal::getJobApplicantEmployment(array $data, boolean $disable_paging)

Get job applicant Employment data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantEmployment

    array APIJobApplicantPortal::validateJobApplicantEmployment(array $data)

Validate job applicant Employment data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant Employment data



### setJobApplicantEmployment

    array APIJobApplicantPortal::setJobApplicantEmployment(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant Employment data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant Employment data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantEmployment

    array APIJobApplicantPortal::deleteJobApplicantEmployment(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant Employment data



### getJobApplicantLanguageOptions

    boolean APIJobApplicantPortal::getJobApplicantLanguageOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantLanguageDefaultData

    array APIJobApplicantPortal::getJobApplicantLanguageDefaultData()

Get default job applicant language data for creating new .



* Visibility: **public**




### getJobApplicantLanguage

    array APIJobApplicantPortal::getJobApplicantLanguage(array $data, boolean $disable_paging)

Get job applicant language data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantLanguage

    array APIJobApplicantPortal::validateJobApplicantLanguage(array $data)

Validate job applicant language data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant language data



### setJobApplicantLanguage

    array APIJobApplicantPortal::setJobApplicantLanguage(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant language data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant language data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantLanguage

    array APIJobApplicantPortal::deleteJobApplicantLanguage(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant language data



### getJobApplicantLicenseOptions

    boolean APIJobApplicantPortal::getJobApplicantLicenseOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantLicenseDefaultData

    array APIJobApplicantPortal::getJobApplicantLicenseDefaultData()

Get default job applicant license data for creating new .



* Visibility: **public**




### getJobApplicantLicense

    array APIJobApplicantPortal::getJobApplicantLicense(array $data, boolean $disable_paging)

Get job applicant license data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantLicense

    array APIJobApplicantPortal::validateJobApplicantLicense(array $data)

Validate job applicant license data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant license data



### setJobApplicantLicense

    array APIJobApplicantPortal::setJobApplicantLicense(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant license data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant license data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantLicense

    array APIJobApplicantPortal::deleteJobApplicantLicense(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant license data



### getJobApplicantLocationOptions

    boolean APIJobApplicantPortal::getJobApplicantLocationOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantLocationDefaultData

    array APIJobApplicantPortal::getJobApplicantLocationDefaultData()

Get default job applicant location data.



* Visibility: **public**




### getJobApplicantLocation

    array APIJobApplicantPortal::getJobApplicantLocation(array $data, boolean $disable_paging)

Get job applicant location data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantLocation

    array APIJobApplicantPortal::validateJobApplicantLocation(array $data)

Validate job applicant location data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant location data



### setJobApplicantLocation

    array APIJobApplicantPortal::setJobApplicantLocation(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant location data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant location data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantLocation

    array APIJobApplicantPortal::deleteJobApplicantLocation(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant location data



### getJobApplicantMembershipOptions

    boolean APIJobApplicantPortal::getJobApplicantMembershipOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantMembershipDefaultData

    array APIJobApplicantPortal::getJobApplicantMembershipDefaultData()

Get default job applicant membership data for creating new .



* Visibility: **public**




### getJobApplicantMembership

    array APIJobApplicantPortal::getJobApplicantMembership(array $data, boolean $disable_paging)

Get job applicant membership data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantMembership

    array APIJobApplicantPortal::validateJobApplicantMembership(array $data)

Validate job applicant membership data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant membership data



### setJobApplicantMembership

    array APIJobApplicantPortal::setJobApplicantMembership(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant membership data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant membership data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantMembership

    array APIJobApplicantPortal::deleteJobApplicantMembership(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant membership data



### getJobApplicantReferenceOptions

    boolean APIJobApplicantPortal::getJobApplicantReferenceOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantReferenceDefaultData

    array APIJobApplicantPortal::getJobApplicantReferenceDefaultData()

Get default job applicant Reference data.



* Visibility: **public**




### getJobApplicantReference

    array APIJobApplicantPortal::getJobApplicantReference(array $data, boolean $disable_paging)

Get job applicant Reference data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantReference

    array APIJobApplicantPortal::validateJobApplicantReference(array $data)

Validate job applicant Reference data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant Reference data



### setJobApplicantReference

    array APIJobApplicantPortal::setJobApplicantReference(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant Reference data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant Reference data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantReference

    array APIJobApplicantPortal::deleteJobApplicantReference(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant Reference data



### getJobApplicantSkillOptions

    boolean APIJobApplicantPortal::getJobApplicantSkillOptions($name, null $parent)





* Visibility: **public**


#### Arguments
* $name **mixed**
* $parent **null**



### getJobApplicantSkillDefaultData

    array APIJobApplicantPortal::getJobApplicantSkillDefaultData()

Get default job applicant skill data for creating new .



* Visibility: **public**




### getJobApplicantSkill

    array APIJobApplicantPortal::getJobApplicantSkill(array $data, boolean $disable_paging)

Get job applicant skill data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### validateJobApplicantSkill

    array APIJobApplicantPortal::validateJobApplicantSkill(array $data)

Validate job applicant skill data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant skill data



### setJobApplicantSkill

    array APIJobApplicantPortal::setJobApplicantSkill(array $data, boolean $validate_only, boolean $ignore_warning)

Set job applicant skill data for one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant skill data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplicantSkill

    array APIJobApplicantPortal::deleteJobApplicantSkill(array $data)

Delete one or more.



* Visibility: **public**


#### Arguments
* $data **array** - job applicant skill data



### getDocument

    array|boolean APIJobApplicantPortal::getDocument(array $data, boolean $disable_paging)

Get document data for one or more documentes.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### getDocumentDefaultData

    array APIJobApplicantPortal::getDocumentDefaultData()

Get default document data for creating new documentes.



* Visibility: **public**




### validateDocument

    array APIJobApplicantPortal::validateDocument(array $data)

Validate document data for one or more documentes.



* Visibility: **public**


#### Arguments
* $data **array** - document data



### getJobApplication

    array APIJobApplicantPortal::getJobApplication(array $data, boolean $disable_paging)

Get job application data for one or more job application.



* Visibility: **public**


#### Arguments
* $data **array** - filter data
* $disable_paging **boolean**



### setDocument

    array APIJobApplicantPortal::setDocument(array $data, boolean $validate_only, boolean $ignore_warning)

Set document data for one or more documentes.



* Visibility: **public**


#### Arguments
* $data **array** - document data
* $validate_only **boolean**
* $ignore_warning **boolean**



### setJobApplication

    array APIJobApplicantPortal::setJobApplication(array $data, boolean $validate_only, boolean $ignore_warning)

Set job application data for one or more job application.



* Visibility: **public**


#### Arguments
* $data **array** - job application data
* $validate_only **boolean**
* $ignore_warning **boolean**



### deleteJobApplication

    array APIJobApplicantPortal::deleteJobApplication(array $data)

Delete one or more job application.



* Visibility: **public**


#### Arguments
* $data **array** - job application data



### deleteDocument

    array APIJobApplicantPortal::deleteDocument(array $data, integer $object_type_id)

Delete one or more documents.



* Visibility: **public**


#### Arguments
* $data **array** - document data
* $object_type_id **integer** - ID



### getRecruitmentPortalConfigOptions

    boolean APIJobApplicantPortal::getRecruitmentPortalConfigOptions(boolean $name, null $parent)





* Visibility: **public**


#### Arguments
* $name **boolean**
* $parent **null**



### getRecruitmentPortalConfig

    array|boolean APIJobApplicantPortal::getRecruitmentPortalConfig(null $data, boolean $disable_paging)





* Visibility: **public**


#### Arguments
* $data **null**
* $disable_paging **boolean**



### getRecruitmentPortalAvailabelFields

    array APIJobApplicantPortal::getRecruitmentPortalAvailabelFields(null $portal_settings)





* Visibility: **public**


#### Arguments
* $portal_settings **null**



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


