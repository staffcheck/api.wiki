GeneralLedgerExport
===============






* Class name: GeneralLedgerExport
* Namespace: 





Properties
----------


### $file_format_options

    public mixed $file_format_options = array('CSV')





* Visibility: **public**


### $file_format

    public mixed $file_format = NULL





* Visibility: **public**


### $set_journal_entry_errors

    public mixed $set_journal_entry_errors





* Visibility: **public**


### $journal_entry_error_msgs

    public mixed $journal_entry_error_msgs = array()





* Visibility: **public**


Methods
-------


### __construct

    mixed GeneralLedgerExport::__construct()

GeneralLedgerExport constructor.



* Visibility: **public**




### isFloat

    boolean GeneralLedgerExport::isFloat($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getFileFormat

    boolean|null GeneralLedgerExport::getFileFormat()





* Visibility: **public**




### setFileFormat

    boolean GeneralLedgerExport::setFileFormat($format)





* Visibility: **public**


#### Arguments
* $format **mixed**



### setJournalEntry

    boolean GeneralLedgerExport::setJournalEntry(object $obj)





* Visibility: **public**


#### Arguments
* $obj **object**



### getCompiledData

    boolean GeneralLedgerExport::getCompiledData()





* Visibility: **public**




### compile

    boolean GeneralLedgerExport::compile()





* Visibility: **public**




### save

    boolean GeneralLedgerExport::save($file_name)





* Visibility: **public**


#### Arguments
* $file_name **mixed**


