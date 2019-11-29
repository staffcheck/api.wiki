Redis_Cache_Lite
===============

Class Redis_Cache_Lite




* Class name: Redis_Cache_Lite
* Namespace: 
* Parent class: Cache_Lite





Properties
----------


### $createdir

    public mixed $createdir = FALSE





* Visibility: **public**


Methods
-------


### __construct

    mixed Redis_Cache_Lite::__construct(array $options)

Redis_Cache_Lite constructor.



* Visibility: **public**


#### Arguments
* $options **array**



### redisConnect

    boolean Redis_Cache_Lite::redisConnect($key)





* Visibility: **public**


#### Arguments
* $key **mixed**



### redisConnectMaster

    boolean Redis_Cache_Lite::redisConnectMaster()





* Visibility: **public**




### setOption

    mixed Redis_Cache_Lite::setOption(string $name, mixed $value)





* Visibility: **public**


#### Arguments
* $name **string**
* $value **mixed**



### get

    boolean|mixed Redis_Cache_Lite::get(string $id, string $group, boolean $doNotTestCacheValidity)





* Visibility: **public**


#### Arguments
* $id **string**
* $group **string**
* $doNotTestCacheValidity **boolean**



### _read

    boolean Redis_Cache_Lite::_read()





* Visibility: **public**




### save

    boolean Redis_Cache_Lite::save(string $data, string $id, string $group)





* Visibility: **public**


#### Arguments
* $data **string**
* $id **string** - UUID
* $group **string**



### _setFileName

    mixed Redis_Cache_Lite::_setFileName(string $id, string $group)





* Visibility: **public**


#### Arguments
* $id **string**
* $group **string**



### _write

    boolean Redis_Cache_Lite::_write(string $data)





* Visibility: **public**


#### Arguments
* $data **string**



### _unlink

    boolean Redis_Cache_Lite::_unlink(string $file, boolean $skip_master)





* Visibility: **public**


#### Arguments
* $file **string**
* $skip_master **boolean**



### clean

    boolean Redis_Cache_Lite::clean(boolean $group, string $mode, boolean $skip_master)





* Visibility: **public**


#### Arguments
* $group **boolean**
* $mode **string**
* $skip_master **boolean**



### writecache

    boolean Redis_Cache_Lite::writecache($filename, $contents, boolean $debug)





* Visibility: **public**


#### Arguments
* $filename **mixed**
* $contents **mixed**
* $debug **boolean**



### readcache

    mixed Redis_Cache_Lite::readcache($filename, $err, $secs2cache, $rsClass)





* Visibility: **public**


#### Arguments
* $filename **mixed**
* $err **mixed**
* $secs2cache **mixed**
* $rsClass **mixed**



### flushall

    boolean Redis_Cache_Lite::flushall(boolean $debug)





* Visibility: **public**


#### Arguments
* $debug **boolean**



### flushcache

    boolean Redis_Cache_Lite::flushcache($filename, boolean $debug)





* Visibility: **public**


#### Arguments
* $filename **mixed**
* $debug **boolean**



### createdir

    boolean Redis_Cache_Lite::createdir($dir, $hash)





* Visibility: **public**


#### Arguments
* $dir **mixed**
* $hash **mixed**


