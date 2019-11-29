InstallSchema_1101C
===============






* Class name: InstallSchema_1101C
* Namespace: 
* Parent class: [InstallSchema_Base](InstallSchema_Base)





Properties
----------


### $schema_sql_file_name

    protected mixed $schema_sql_file_name = NULL





* Visibility: **protected**


### $schema_failure_state_file

    public mixed $schema_failure_state_file = NULL





* Visibility: **public**


### $version

    protected mixed $version = NULL





* Visibility: **protected**


### $db

    protected mixed $db = NULL





* Visibility: **protected**


### $is_upgrade

    protected mixed $is_upgrade = FALSE





* Visibility: **protected**


### $install_obj

    protected mixed $install_obj = FALSE





* Visibility: **protected**


Methods
-------


### preInstall

    boolean InstallSchema_1101C::preInstall()





* Visibility: **public**




### postInstall

    boolean InstallSchema_1101C::postInstall()





* Visibility: **public**




### convert

    mixed InstallSchema_1101C::convert($type)





* Visibility: **public**


#### Arguments
* $type **mixed**



### convertDocuments

    mixed InstallSchema_1101C::convertDocuments()





* Visibility: **public**




### convertClientPayments

    mixed InstallSchema_1101C::convertClientPayments()





* Visibility: **public**




### convertInvoiceShippingLabels

    mixed InstallSchema_1101C::convertInvoiceShippingLabels()





* Visibility: **public**




### renameFile

    mixed InstallSchema_1101C::renameFile($before, $after, $counter)





* Visibility: **public**


#### Arguments
* $before **mixed**
* $after **mixed**
* $counter **mixed**



### __construct

    mixed InstallSchema_Base::__construct(boolean $install_obj)

InstallSchema_Base constructor.



* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $install_obj **boolean**



### setDatabaseConnection

    mixed InstallSchema_Base::setDatabaseConnection($db)





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $db **mixed**



### getDatabaseConnection

    null InstallSchema_Base::getDatabaseConnection()





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### setIsUpgrade

    mixed InstallSchema_Base::setIsUpgrade($val)





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $val **mixed**



### getIsUpgrade

    boolean InstallSchema_Base::getIsUpgrade()





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### setVersion

    mixed InstallSchema_Base::setVersion($value)





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $value **mixed**



### getVersion

    null InstallSchema_Base::getVersion()





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### setSchemaSQLFilename

    mixed InstallSchema_Base::setSchemaSQLFilename($file_name)





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $file_name **mixed**



### getSchemaSQLFilename

    null InstallSchema_Base::getSchemaSQLFilename()





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### getSchemaGroup

    string InstallSchema_Base::getSchemaGroup()





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### checkTableExists

    boolean InstallSchema_Base::checkTableExists($table_name)





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $table_name **mixed**



### getSchemaSQLFileData

    boolean|string InstallSchema_Base::getSchemaSQLFileData()





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### removeSchemaSQLFileComments

    string InstallSchema_Base::removeSchemaSQLFileComments($sql)





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $sql **mixed**



### replaceSQLVariables

    mixed InstallSchema_Base::replaceSQLVariables($sql)





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)


#### Arguments
* $sql **mixed**



### _InstallSchema

    boolean InstallSchema_Base::_InstallSchema()





* Visibility: **private**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### _postPostInstall

    boolean InstallSchema_Base::_postPostInstall()





* Visibility: **private**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)




### InstallSchema

    boolean InstallSchema_Base::InstallSchema()





* Visibility: **public**
* This method is defined by [InstallSchema_Base](InstallSchema_Base)



