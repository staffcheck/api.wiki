SugarCRMReturnHandler
===============

Class SugarCRMReturnHandler




* Class name: SugarCRMReturnHandler
* Namespace: 





Properties
----------


### $result_data

    protected mixed $result_data = NULL





* Visibility: **protected**


### $select_fields

    protected mixed $select_fields = array()





* Visibility: **protected**


### $limit

    protected mixed $limit = NULL





* Visibility: **protected**


Methods
-------


### __construct

    mixed SugarCRMReturnHandler::__construct($result_data, array $select_fields, string $limit)

SugarCRMReturnHandler constructor.



* Visibility: **public**


#### Arguments
* $result_data **mixed**
* $select_fields **array**
* $limit **string**



### convertFromNameValueList

    array|boolean SugarCRMReturnHandler::convertFromNameValueList($data)





* Visibility: **public**


#### Arguments
* $data **mixed**



### isFault

    boolean SugarCRMReturnHandler::isFault()





* Visibility: **public**




### isValid

    boolean SugarCRMReturnHandler::isValid()





* Visibility: **public**




### getRecordCount

    boolean|integer SugarCRMReturnHandler::getRecordCount()





* Visibility: **public**




### getRow

    array|boolean SugarCRMReturnHandler::getRow(array $select_fields)





* Visibility: **public**


#### Arguments
* $select_fields **array**



### getOne

    boolean|mixed SugarCRMReturnHandler::getOne()





* Visibility: **public**




### handleResult

    array|boolean SugarCRMReturnHandler::handleResult($result, array $select_fields, string $limit)





* Visibility: **public**


#### Arguments
* $result **mixed**
* $select_fields **array**
* $limit **string**



### getResult

    array|boolean SugarCRMReturnHandler::getResult(array $select_fields, string $limit)





* Visibility: **public**


#### Arguments
* $select_fields **array**
* $limit **string**


