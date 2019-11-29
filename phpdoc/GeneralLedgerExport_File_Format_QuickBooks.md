GeneralLedgerExport_File_Format_QuickBooks
===============






* Class name: GeneralLedgerExport_File_Format_QuickBooks
* Namespace: 
* Parent class: [GeneralLedgerExport](GeneralLedgerExport)





Properties
----------


### $data

    public mixed $data = NULL





* Visibility: **public**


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
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)




### toDate

    false|string GeneralLedgerExport_File_Format_QuickBooks::toDate(integer $epoch)





* Visibility: **private**


#### Arguments
* $epoch **integer** - EPOCH



### compileRecords

    array|boolean GeneralLedgerExport_File_Format_QuickBooks::compileRecords()





* Visibility: **private**




### _compile

    boolean|string GeneralLedgerExport_File_Format_QuickBooks::_compile()





* Visibility: **public**




### isFloat

    boolean GeneralLedgerExport::isFloat($value)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)


#### Arguments
* $value **mixed**



### getFileFormat

    boolean|null GeneralLedgerExport::getFileFormat()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)




### setFileFormat

    boolean GeneralLedgerExport::setFileFormat($format)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)


#### Arguments
* $format **mixed**



### setJournalEntry

    boolean GeneralLedgerExport::setJournalEntry(object $obj)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)


#### Arguments
* $obj **object**



### getCompiledData

    boolean GeneralLedgerExport::getCompiledData()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)




### compile

    boolean GeneralLedgerExport::compile()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)




### save

    boolean GeneralLedgerExport::save($file_name)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)


#### Arguments
* $file_name **mixed**


