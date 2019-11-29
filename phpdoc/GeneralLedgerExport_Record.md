GeneralLedgerExport_Record
===============






* Class name: GeneralLedgerExport_Record
* Namespace: 
* Parent class: [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)





Properties
----------


### $record_data

    public mixed $record_data = NULL





* Visibility: **public**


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


### getType

    boolean GeneralLedgerExport_Record::getType()





* Visibility: **public**




### setType

    boolean GeneralLedgerExport_Record::setType($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getAmount

    boolean|string GeneralLedgerExport_Record::getAmount()





* Visibility: **public**




### setAmount

    boolean GeneralLedgerExport_Record::setAmount($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### getAccount

    boolean GeneralLedgerExport_Record::getAccount()





* Visibility: **public**




### setAccount

    boolean GeneralLedgerExport_Record::setAccount($value)





* Visibility: **public**


#### Arguments
* $value **mixed**



### Validate

    boolean GeneralLedgerExport_Record::Validate(boolean $ignore_warning)





* Visibility: **public**


#### Arguments
* $ignore_warning **boolean**



### __construct

    mixed GeneralLedgerExport::__construct()

GeneralLedgerExport constructor.



* Visibility: **public**
* This method is defined by [GeneralLedgerExport](GeneralLedgerExport)




### getDate

    boolean GeneralLedgerExport_JournalEntry::getDate()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)




### setDate

    boolean GeneralLedgerExport_JournalEntry::setDate($value)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)


#### Arguments
* $value **mixed**



### getSource

    boolean GeneralLedgerExport_JournalEntry::getSource()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)




### setSource

    boolean GeneralLedgerExport_JournalEntry::setSource($value)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)


#### Arguments
* $value **mixed**



### getComment

    boolean GeneralLedgerExport_JournalEntry::getComment()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)




### setComment

    boolean GeneralLedgerExport_JournalEntry::setComment($value)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)


#### Arguments
* $value **mixed**



### getRecords

    boolean GeneralLedgerExport_JournalEntry::getRecords()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)




### setRecord

    boolean GeneralLedgerExport_JournalEntry::setRecord(object $obj)





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)


#### Arguments
* $obj **object**



### combineRecords

    boolean GeneralLedgerExport_JournalEntry::combineRecords()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)




### checkBalance

    boolean GeneralLedgerExport_JournalEntry::checkBalance()





* Visibility: **public**
* This method is defined by [GeneralLedgerExport_JournalEntry](GeneralLedgerExport_JournalEntry)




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


