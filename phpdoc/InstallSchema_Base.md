InstallSchema_Base
===============






* Class name: InstallSchema_Base
* Namespace: 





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


### __construct

    mixed InstallSchema_Base::__construct(boolean $install_obj)

InstallSchema_Base constructor.



* Visibility: **public**


#### Arguments
* $install_obj **boolean**



### setDatabaseConnection

    mixed InstallSchema_Base::setDatabaseConnection($db)





* Visibility: **public**


#### Arguments
* $db **mixed**



### getDatabaseConnection

    null InstallSchema_Base::getDatabaseConnection()





* Visibility: **public**




### setIsUpgrade

    mixed InstallSchema_Base::setIsUpgrade($val)





* Visibility: **public**


#### Arguments
* $val **mixed**



### getIsUpgrade

    boolean InstallSchema_Base::getIsUpgrade()





* Visibility: **public**




### setVersion

    mixed InstallSchema_Base::setVersion($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getVersion

    null InstallSchema_Base::getVersion()





* Visibility: **public**




### setSchemaSQLFilename

    mixed InstallSchema_Base::setSchemaSQLFilename($file_name)





* Visibility: **public**


#### Arguments
* $file_name **mixed**



### getSchemaSQLFilename

    null InstallSchema_Base::getSchemaSQLFilename()





* Visibility: **public**




### getSchemaGroup

    string InstallSchema_Base::getSchemaGroup()





* Visibility: **public**




### checkTableExists

    boolean InstallSchema_Base::checkTableExists($table_name)





* Visibility: **public**


#### Arguments
* $table_name **mixed**



### getSchemaSQLFileData

    boolean|string InstallSchema_Base::getSchemaSQLFileData()





* Visibility: **public**




### removeSchemaSQLFileComments

    string InstallSchema_Base::removeSchemaSQLFileComments($sql)





* Visibility: **public**


#### Arguments
* $sql **mixed**



### replaceSQLVariables

    mixed InstallSchema_Base::replaceSQLVariables($sql)





* Visibility: **public**


#### Arguments
* $sql **mixed**



### _InstallSchema

    boolean InstallSchema_Base::_InstallSchema()





* Visibility: **private**




### _postPostInstall

    boolean InstallSchema_Base::_postPostInstall()





* Visibility: **private**




### InstallSchema

    boolean InstallSchema_Base::InstallSchema()





* Visibility: **public**



