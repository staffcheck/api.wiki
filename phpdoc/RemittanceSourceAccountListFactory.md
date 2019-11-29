RemittanceSourceAccountListFactory
===============






* Class name: RemittanceSourceAccountListFactory
* Namespace: 
* Parent class: [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)
* This class implements: IteratorAggregate




Properties
----------


### $table

    protected mixed $table = 'remittance_source_account'





* Visibility: **protected**


### $pk_sequence_name

    protected mixed $pk_sequence_name = 'remittance_source_account_id_seq'





* Visibility: **protected**


### $legal_entity_obj

    protected mixed $legal_entity_obj = NULL





* Visibility: **protected**


### $currency_obj

    protected mixed $currency_obj = NULL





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

    \RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getAll(integer $limit, integer $page, array $where, array $order)





* Visibility: **public**


#### Arguments
* $limit **integer** - Limit the number of records returned
* $page **integer** - Page number of records to return for pagination
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getById

    boolean|\RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getById(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByCompanyId

    boolean|\RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getByCompanyId(string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByIdAndCompanyId

    boolean|\RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getByIdAndCompanyId(string $id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByLegalEntityIdAndCompanyId

    boolean|\RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getByLegalEntityIdAndCompanyId(string $id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByLegalEntityIdAndTypeIdAndCompanyId

    boolean|\RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getByLegalEntityIdAndTypeIdAndCompanyId(string $id, $type_id, string $company_id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $type_id **mixed**
* $company_id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getByLegalEntityId

    boolean|\RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getByLegalEntityId(string $id, array $where, array $order)





* Visibility: **public**


#### Arguments
* $id **string** - UUID
* $where **array** - Additional SQL WHERE clause in format of array( $column =&gt; $filter, ... ). ie: array( &#039;id&#039; =&gt; 1, ... )
* $order **array** - Sort order passed to SQL in format of array( $column =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... ). ie: array( &#039;id&#039; =&gt; &#039;asc&#039;, &#039;name&#039; =&gt; &#039;desc&#039;, ... )



### getAPISearchByCompanyIdAndArrayCriteria

    boolean|\RemittanceSourceAccountListFactory RemittanceSourceAccountListFactory::getAPISearchByCompanyIdAndArrayCriteria(string $company_id, $filter_data, integer $limit, integer $page, array $where, array $order)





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

    boolean RemittanceSourceAccountFactory::getCompanyObject()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### getCurrencyObject

    boolean RemittanceSourceAccountFactory::getCurrencyObject()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### getLegalEntityObject

    boolean RemittanceSourceAccountFactory::getLegalEntityObject()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### getCompany

    boolean|mixed RemittanceSourceAccountFactory::getCompany()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setCompany

    boolean RemittanceSourceAccountFactory::setCompany($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getLegalEntity

    boolean|mixed RemittanceSourceAccountFactory::getLegalEntity()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setLegalEntity

    boolean RemittanceSourceAccountFactory::setLegalEntity($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getCurrency

    boolean|mixed RemittanceSourceAccountFactory::getCurrency()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setCurrency

    boolean RemittanceSourceAccountFactory::setCurrency($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getStatus

    integer RemittanceSourceAccountFactory::getStatus()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setStatus

    boolean RemittanceSourceAccountFactory::setStatus($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getType

    integer RemittanceSourceAccountFactory::getType()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setType

    boolean RemittanceSourceAccountFactory::setType($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getCountry

    boolean|mixed RemittanceSourceAccountFactory::getCountry()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setCountry

    boolean RemittanceSourceAccountFactory::setCountry($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getDataFormat

    integer RemittanceSourceAccountFactory::getDataFormat()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setDataFormat

    boolean RemittanceSourceAccountFactory::setDataFormat($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### isUniqueName

    boolean RemittanceSourceAccountFactory::isUniqueName($name)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $name **mixed**



### getName

    boolean|mixed RemittanceSourceAccountFactory::getName()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setName

    boolean RemittanceSourceAccountFactory::setName($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getDescription

    boolean|mixed RemittanceSourceAccountFactory::getDescription()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setDescription

    boolean RemittanceSourceAccountFactory::setDescription($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getLastTransactionNumber

    boolean|mixed RemittanceSourceAccountFactory::getLastTransactionNumber()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### getNextTransactionNumber

    integer RemittanceSourceAccountFactory::getNextTransactionNumber()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setLastTransactionNumber

    boolean RemittanceSourceAccountFactory::setLastTransactionNumber($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue1

    boolean|mixed RemittanceSourceAccountFactory::getValue1()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue1

    boolean RemittanceSourceAccountFactory::setValue1($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue2

    boolean|mixed RemittanceSourceAccountFactory::getValue2()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue2

    boolean RemittanceSourceAccountFactory::setValue2($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getSecureValue3

    boolean|string RemittanceSourceAccountFactory::getSecureValue3($account)

VALUE 3 is the account number. It needs to be encrypted.



* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $account **mixed**



### getValue3

    boolean|string RemittanceSourceAccountFactory::getValue3()

VALUE 3 is the account number. It needs to be encrypted.



* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue3

    boolean RemittanceSourceAccountFactory::setValue3($value)

VALUE 3 is the account number. It needs to be encrypted.



* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue4

    boolean|mixed RemittanceSourceAccountFactory::getValue4()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue4

    boolean RemittanceSourceAccountFactory::setValue4($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue5

    boolean|mixed RemittanceSourceAccountFactory::getValue5()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue5

    boolean RemittanceSourceAccountFactory::setValue5($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue6

    boolean|mixed RemittanceSourceAccountFactory::getValue6()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue6

    boolean RemittanceSourceAccountFactory::setValue6($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue7

    boolean|mixed RemittanceSourceAccountFactory::getValue7()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue7

    boolean RemittanceSourceAccountFactory::setValue7($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue8

    boolean|mixed RemittanceSourceAccountFactory::getValue8()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue8

    boolean RemittanceSourceAccountFactory::setValue8($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue9

    boolean|mixed RemittanceSourceAccountFactory::getValue9()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue9

    boolean RemittanceSourceAccountFactory::setValue9($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue10

    boolean|mixed RemittanceSourceAccountFactory::getValue10()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue10

    boolean RemittanceSourceAccountFactory::setValue10($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue11

    boolean|mixed RemittanceSourceAccountFactory::getValue11()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue11

    boolean RemittanceSourceAccountFactory::setValue11($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue12

    boolean|mixed RemittanceSourceAccountFactory::getValue12()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue12

    boolean RemittanceSourceAccountFactory::setValue12($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue13

    boolean|mixed RemittanceSourceAccountFactory::getValue13()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue13

    boolean RemittanceSourceAccountFactory::setValue13($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue14

    boolean|mixed RemittanceSourceAccountFactory::getValue14()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue14

    boolean RemittanceSourceAccountFactory::setValue14($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue15

    boolean|mixed RemittanceSourceAccountFactory::getValue15()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue15

    boolean RemittanceSourceAccountFactory::setValue15($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue16

    boolean|mixed RemittanceSourceAccountFactory::getValue16()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue16

    boolean RemittanceSourceAccountFactory::setValue16($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue17

    boolean|mixed RemittanceSourceAccountFactory::getValue17()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue17

    boolean RemittanceSourceAccountFactory::setValue17($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue18

    boolean|mixed RemittanceSourceAccountFactory::getValue18()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue18

    boolean RemittanceSourceAccountFactory::setValue18($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue19

    boolean|mixed RemittanceSourceAccountFactory::getValue19()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue19

    boolean RemittanceSourceAccountFactory::setValue19($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue20

    boolean|mixed RemittanceSourceAccountFactory::getValue20()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue20

    boolean RemittanceSourceAccountFactory::setValue20($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue21

    boolean|mixed RemittanceSourceAccountFactory::getValue21()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue21

    boolean RemittanceSourceAccountFactory::setValue21($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue22

    boolean|mixed RemittanceSourceAccountFactory::getValue22()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue22

    boolean RemittanceSourceAccountFactory::setValue22($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue23

    boolean|mixed RemittanceSourceAccountFactory::getValue23()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue23

    boolean RemittanceSourceAccountFactory::setValue23($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue24

    boolean|mixed RemittanceSourceAccountFactory::getValue24()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue24

    boolean RemittanceSourceAccountFactory::setValue24($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue25

    boolean|mixed RemittanceSourceAccountFactory::getValue25()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue25

    boolean RemittanceSourceAccountFactory::setValue25($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue26

    boolean|mixed RemittanceSourceAccountFactory::getValue26()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue26

    boolean RemittanceSourceAccountFactory::setValue26($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue27

    boolean|mixed RemittanceSourceAccountFactory::getValue27()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue27

    boolean RemittanceSourceAccountFactory::setValue27($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getSecureValue28

    boolean|string RemittanceSourceAccountFactory::getSecureValue28($account)

VALUE 28 is the return account number. It needs to be encrypted.



* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $account **mixed**



### getValue28

    boolean|string RemittanceSourceAccountFactory::getValue28()

VALUE 28 is the return account number. It needs to be encrypted.



* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue28

    boolean RemittanceSourceAccountFactory::setValue28($value)

VALUE 28 is the return account number. It needs to be encrypted.



* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue29

    boolean|mixed RemittanceSourceAccountFactory::getValue29()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue29

    boolean RemittanceSourceAccountFactory::setValue29($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### getValue30

    boolean|mixed RemittanceSourceAccountFactory::getValue30()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setValue30

    boolean RemittanceSourceAccountFactory::setValue30($value)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $value **mixed**



### isSignatureExists

    boolean RemittanceSourceAccountFactory::isSignatureExists()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### getSignatureFileName

    boolean|string RemittanceSourceAccountFactory::getSignatureFileName(string $company_id, string $id)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID



### cleanStoragePath

    boolean RemittanceSourceAccountFactory::cleanStoragePath(string $company_id, string $id)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID



### getStoragePath

    boolean|string RemittanceSourceAccountFactory::getStoragePath(string $company_id, string $id)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $company_id **string** - UUID
* $id **string** - UUID



### Validate

    boolean RemittanceSourceAccountFactory::Validate(boolean $ignore_warning)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $ignore_warning **boolean**



### preSave

    boolean RemittanceSourceAccountFactory::preSave()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### postSave

    boolean RemittanceSourceAccountFactory::postSave()





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)




### setObjectFromArray

    boolean RemittanceSourceAccountFactory::setObjectFromArray($data)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $data **mixed**



### getObjectAsArray

    array RemittanceSourceAccountFactory::getObjectAsArray(null $include_columns)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $include_columns **null**



### getArrayByListFactory

    array|boolean RemittanceSourceAccountFactory::getArrayByListFactory($lf, boolean $include_blank)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


#### Arguments
* $lf **mixed**
* $include_blank **boolean**



### addLog

    boolean RemittanceSourceAccountFactory::addLog($log_action)





* Visibility: **public**
* This method is defined by [RemittanceSourceAccountFactory](RemittanceSourceAccountFactory)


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



