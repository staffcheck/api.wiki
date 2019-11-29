TimeClock
===============






* Class name: TimeClock
* Namespace: 





Properties
----------


### $type_options

    public mixed $type_options = array(100 => 'TTA8', 110 => 'TTF4', 120 => 'TTS300', 200 => 'ACTAtek')





* Visibility: **public**


### $data

    public mixed $data = NULL





* Visibility: **public**


### $obj

    public mixed $obj = NULL





* Visibility: **public**


Methods
-------


### __construct

    mixed TimeClock::__construct(null $clock_type, integer $timeout)

TimeClock constructor.



* Visibility: **public**


#### Arguments
* $clock_type **null**
* $timeout **integer**



### getObject

    boolean|null TimeClock::getObject()





* Visibility: **private**




### getType

    mixed TimeClock::getType()





* Visibility: **private**




### setType

    boolean TimeClock::setType($value)





* Visibility: **private**


#### Arguments
* $value **mixed**



### __call

    boolean|mixed TimeClock::__call($function_name, array $args)





* Visibility: **public**


#### Arguments
* $function_name **mixed**
* $args **array**



### Poll

    boolean TimeClock::Poll(object $c_obj, object $s_obj)





* Visibility: **public**


#### Arguments
* $c_obj **object**
* $s_obj **object**



### Push

    boolean TimeClock::Push(object $c_obj, object $s_obj, boolean $quick)





* Visibility: **public**


#### Arguments
* $c_obj **object**
* $s_obj **object**
* $quick **boolean**



### DeleteAllData

    boolean TimeClock::DeleteAllData()





* Visibility: **public**




### setModeFlag

    boolean TimeClock::setModeFlag($mode_flags)





* Visibility: **public**


#### Arguments
* $mode_flags **mixed**


