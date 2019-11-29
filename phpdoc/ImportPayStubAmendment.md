ImportPayStubAmendment
===============






* Class name: ImportPayStubAmendment
* Namespace: 
* Parent class: [Import](Import)





Properties
----------


### $class_name

    public mixed $class_name = NULL





* Visibility: **public**


### $pay_stub_account_options

    public mixed $pay_stub_account_options = FALSE





* Visibility: **public**


### $company_id

    public mixed $company_id = NULL





* Visibility: **public**


### $user_id

    public mixed $user_id = NULL





* Visibility: **public**


### $user_id_cache

    private mixed $user_id_cache = NULL





* Visibility: **private**


### $obj

    public mixed $obj = NULL





* Visibility: **public**


### $data

    public mixed $data = array()





* Visibility: **public**


### $company_obj

    protected mixed $company_obj = NULL





* Visibility: **protected**


### $progress_bar_obj

    protected mixed $progress_bar_obj = NULL





* Visibility: **protected**


### $AMF_message_id

    protected mixed $AMF_message_id = NULL





* Visibility: **protected**


### $branch_options

    public mixed $branch_options = FALSE





* Visibility: **public**


### $branch_manual_id_options

    public mixed $branch_manual_id_options = FALSE





* Visibility: **public**


### $department_options

    public mixed $department_options = FALSE





* Visibility: **public**


### $department_manual_id_options

    public mixed $department_manual_id_options = FALSE





* Visibility: **public**


### $job_options

    public mixed $job_options = FALSE





* Visibility: **public**


### $job_manual_id_options

    public mixed $job_manual_id_options = FALSE





* Visibility: **public**


### $job_item_options

    public mixed $job_item_options = FALSE





* Visibility: **public**


### $job_item_manual_id_options

    public mixed $job_item_manual_id_options = FALSE





* Visibility: **public**


### $search_column_priority

    protected mixed $search_column_priority = NULL





* Visibility: **protected**


Methods
-------


### _getFactoryOptions

    boolean Import::_getFactoryOptions($name, null $parent)





* Visibility: **protected**
* This method is defined by [Import](Import)


#### Arguments
* $name **mixed**
* $parent **null**



### _preParseRow

    mixed ImportPayStubAmendment::_preParseRow($row_number, $raw_row)





* Visibility: **public**


#### Arguments
* $row_number **mixed**
* $raw_row **mixed**



### _postParseRow

    mixed ImportPayStubAmendment::_postParseRow($row_number, $raw_row)





* Visibility: **public**


#### Arguments
* $row_number **mixed**
* $raw_row **mixed**



### _import

    mixed ImportPayStubAmendment::_import(integer $validate_only)





* Visibility: **public**


#### Arguments
* $validate_only **integer** - EPOCH



### getPayStubAccountOptions

    boolean ImportPayStubAmendment::getPayStubAccountOptions()





* Visibility: **public**




### parse_pay_stub_entry_name

    array|boolean|integer|mixed ImportPayStubAmendment::parse_pay_stub_entry_name($input, null $default_value, null $parse_hint)





* Visibility: **public**


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### parse_effective_date

    false|integer ImportPayStubAmendment::parse_effective_date($input, null $default_value, null $parse_hint)





* Visibility: **public**


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### parse_status

    array|boolean|mixed ImportPayStubAmendment::parse_status($input, null $default_value, null $parse_hint)





* Visibility: **public**


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### parse_type

    array|boolean|mixed ImportPayStubAmendment::parse_type($input, null $default_value, null $parse_hint)





* Visibility: **public**


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### parse_amount

    mixed ImportPayStubAmendment::parse_amount($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_rate

    mixed ImportPayStubAmendment::parse_rate($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_units

    mixed ImportPayStubAmendment::parse_units($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### getObject

    null|object Import::getObject()





* Visibility: **public**
* This method is defined by [Import](Import)




### getCompanyObject

    boolean Import::getCompanyObject()





* Visibility: **public**
* This method is defined by [Import](Import)




### getProgressBarObject

    null|\ProgressBar Import::getProgressBarObject()





* Visibility: **public**
* This method is defined by [Import](Import)




### getAMFMessageID

    boolean|null Import::getAMFMessageID()





* Visibility: **public**
* This method is defined by [Import](Import)




### setAMFMessageID

    boolean Import::setAMFMessageID(string $id)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $id **string** - UUID



### getOptions

    array|boolean|mixed Import::getOptions($name, null $parent)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $name **mixed**
* $parent **null**



### getRawDataLines

    integer|boolean Import::getRawDataLines()





* Visibility: **public**
* This method is defined by [Import](Import)




### getRawData

    array|boolean|mixed Import::getRawData(integer $limit)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $limit **integer** - Limit the number of records returned



### setRawData

    boolean Import::setRawData($value)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $value **mixed**



### getRawDataFromFile

    boolean Import::getRawDataFromFile()





* Visibility: **public**
* This method is defined by [Import](Import)




### saveRawDataToFile

    boolean|integer Import::saveRawDataToFile($data)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $data **mixed**



### getRawDataColumns

    array|boolean Import::getRawDataColumns()





* Visibility: **public**
* This method is defined by [Import](Import)




### getParsedData

    mixed Import::getParsedData()





* Visibility: **public**
* This method is defined by [Import](Import)




### setParsedData

    boolean Import::setParsedData($value)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $value **mixed**



### generateColumnMap

    array|boolean Import::generateColumnMap()





* Visibility: **public**
* This method is defined by [Import](Import)




### mergeColumnMap

    mixed Import::mergeColumnMap($saved_column_map)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $saved_column_map **mixed**



### getColumnMap

    mixed Import::getColumnMap()





* Visibility: **public**
* This method is defined by [Import](Import)




### setColumnMap

    boolean Import::setColumnMap($import_map_arr)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $import_map_arr **mixed**



### getImportOptions

    boolean|mixed|null Import::getImportOptions(null $key)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $key **null**



### setImportOptions

    boolean Import::setImportOptions($value)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $value **mixed**



### callInputParseFunction

    mixed|string Import::callInputParseFunction($function_name, $map_data, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $function_name **mixed**
* $map_data **mixed**
* $raw_row **null**



### preProcess

    boolean Import::preProcess()





* Visibility: **public**
* This method is defined by [Import](Import)




### mapRowData

    boolean Import::mapRowData($column_map, $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $column_map **mixed**
* $raw_row **mixed**



### preParseRow

    mixed Import::preParseRow($row_number, $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $row_number **mixed**
* $raw_row **mixed**



### postParseRow

    mixed Import::postParseRow($row_number, $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $row_number **mixed**
* $raw_row **mixed**



### parseData

    boolean Import::parseData()





* Visibility: **public**
* This method is defined by [Import](Import)




### process

    boolean Import::process(boolean $validate_only)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $validate_only **boolean**



### getLocalFileData

    array|boolean Import::getLocalFileData()





* Visibility: **public**
* This method is defined by [Import](Import)




### getRemoteFileName

    mixed Import::getRemoteFileName()





* Visibility: **public**
* This method is defined by [Import](Import)




### setRemoteFileName

    boolean Import::setRemoteFileName($value)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $value **mixed**



### getLocalFileName

    string Import::getLocalFileName()





* Visibility: **public**
* This method is defined by [Import](Import)




### cleanStoragePath

    boolean Import::cleanStoragePath(string $company_id)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $company_id **string** - UUID



### getStoragePath

    boolean|string Import::getStoragePath(string $company_id)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $company_id **string** - UUID



### renameLocalFile

    boolean Import::renameLocalFile()





* Visibility: **public**
* This method is defined by [Import](Import)




### deleteLocalFile

    boolean Import::deleteLocalFile()





* Visibility: **public**
* This method is defined by [Import](Import)




### findClosestMatch

    array|boolean|mixed Import::findClosestMatch($input, $options, integer $match_percent)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $options **mixed**
* $match_percent **integer**



### getUserObject

    boolean Import::getUserObject(string $user_id)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $user_id **string** - UUID



### getUserIdentificationColumns

    array|null Import::getUserIdentificationColumns()





* Visibility: **public**
* This method is defined by [Import](Import)




### getUserIDByRowData

    boolean Import::getUserIDByRowData($raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $raw_row **mixed**



### _parse_name

    mixed|string Import::_parse_name($column, $input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $column **mixed**
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_first_name

    mixed|string Import::parse_first_name($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_middle_name

    mixed|string Import::parse_middle_name($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_last_name

    mixed|string Import::parse_last_name($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_postal_code

    string Import::parse_postal_code($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_phone

    mixed Import::parse_phone($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_work_phone

    mixed Import::parse_work_phone($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_home_phone

    mixed Import::parse_home_phone($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_fax_phone

    mixed Import::parse_fax_phone($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_date

    false|integer Import::parse_date($input, null $default_value, null $parse_hint)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### parse_time_unit

    boolean|float|integer|\number|string Import::parse_time_unit($input, null $default_value, null $parse_hint)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### parse_sex

    integer Import::parse_sex($input, null $default_value, null $parse_hint, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $raw_row **null**



### parse_country

    array|boolean|mixed Import::parse_country($input, null $default_value, null $parse_hint)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### parse_province

    array|boolean|mixed|string Import::parse_province($input, null $default_value, null $parse_hint, null $map_data, null $raw_row)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**
* $map_data **null**
* $raw_row **null**



### getBranchOptions

    boolean Import::getBranchOptions()





* Visibility: **public**
* This method is defined by [Import](Import)




### parse_branch

    array|boolean|integer|mixed Import::parse_branch($input, null $default_value, null $parse_hint)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### getDepartmentOptions

    boolean Import::getDepartmentOptions()





* Visibility: **public**
* This method is defined by [Import](Import)




### parse_department

    array|boolean|integer|mixed Import::parse_department($input, null $default_value, null $parse_hint)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### getJobOptions

    boolean Import::getJobOptions()





* Visibility: **public**
* This method is defined by [Import](Import)




### parse_job

    array|boolean|integer|mixed Import::parse_job($input, null $default_value, null $parse_hint)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**



### getJobItemOptions

    boolean Import::getJobItemOptions()





* Visibility: **public**
* This method is defined by [Import](Import)




### parse_job_item

    array|boolean|integer|mixed Import::parse_job_item($input, null $default_value, null $parse_hint)





* Visibility: **public**
* This method is defined by [Import](Import)


#### Arguments
* $input **mixed**
* $default_value **null**
* $parse_hint **null**


