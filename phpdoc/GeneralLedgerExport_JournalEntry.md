GeneralLedgerExport_JournalEntry
===============






* Class name: GeneralLedgerExport_JournalEntry
* Namespace: 
* Parent class: [GeneralLedgerExport](GeneralLedgerExport)





Properties
----------


### $journal_entry_data

    public mixed $journal_entry_data = NULL





* Visibility: **public**


### $journal_entry_error_msg

    public mixed $journal_entry_error_msg = NULL





* Visibility: **public**


### $ignore_balance_check

    public mixed $ignore_balance_check = FALSE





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




### getDate

    boolean GeneralLedgerExport_JournalEntry::getDate()





* Visibility: **public**




### setDate

    boolean GeneralLedgerExport_JournalEntry::setDate($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getSource

    boolean GeneralLedgerExport_JournalEntry::getSource()





* Visibility: **public**




### setSource

    boolean GeneralLedgerExport_JournalEntry::setSource($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getComment

    boolean GeneralLedgerExport_JournalEntry::getComment()





* Visibility: **public**




### setComment

    boolean GeneralLedgerExport_JournalEntry::setComment($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getRecords

    boolean GeneralLedgerExport_JournalEntry::getRecords()





* Visibility: **public**




### setRecord

    boolean GeneralLedgerExport_JournalEntry::setRecord(object $obj)





* Visibility: **public**


#### Arguments
* $obj **object**



### combineRecords

    boolean GeneralLedgerExport_JournalEntry::combineRecords()





* Visibility: **public**




### checkBalance

    boolean GeneralLedgerExport_JournalEntry::checkBalance()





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


