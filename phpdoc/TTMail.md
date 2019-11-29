TTMail
===============






* Class name: TTMail
* Namespace: 





Properties
----------


### $mime_obj

    private mixed $mime_obj = NULL





* Visibility: **private**


### $mail_obj

    private mixed $mail_obj = NULL





* Visibility: **private**


### $data

    private mixed $data = NULL





* Visibility: **private**


### $default_mime_config

    public mixed $default_mime_config = array('html_charset' => 'UTF-8', 'text_charset' => 'UTF-8', 'head_charset' => 'UTF-8')





* Visibility: **public**


Methods
-------


### __construct

    mixed TTMail::__construct()

TTMail constructor.



* Visibility: **public**




### getMimeObject

    \Mail_Mime|null TTMail::getMimeObject()





* Visibility: **public**




### getMailObject

    null|object TTMail::getMailObject()





* Visibility: **public**




### getDeliveryMethod

    string TTMail::getDeliveryMethod()





* Visibility: **public**




### getSMTPConfig

    array TTMail::getSMTPConfig()





* Visibility: **public**




### getMIMEHeaders

    array TTMail::getMIMEHeaders()





* Visibility: **public**




### getHeaders

    boolean TTMail::getHeaders()





* Visibility: **public**




### setHeaders

    boolean TTMail::setHeaders($headers, boolean $include_default)





* Visibility: **public**


#### Arguments
* $headers **mixed**
* $include_default **boolean**



### getTo

    boolean TTMail::getTo()





* Visibility: **public**




### setTo

    boolean TTMail::setTo($email)





* Visibility: **public**


#### Arguments
* $email **mixed**



### getBody

    boolean TTMail::getBody()





* Visibility: **public**




### setBody

    boolean TTMail::setBody($body)





* Visibility: **public**


#### Arguments
* $body **mixed**



### setDefaultTXTBody

    mixed TTMail::setDefaultTXTBody()

Adds a plain text body to an HTML email stating that it contains HTML content.



* Visibility: **public**




### parseEmailAddress

    mixed TTMail::parseEmailAddress($address)

Extracts just the email address part from a string that may contain the name part, etc.

..

* Visibility: **public**


#### Arguments
* $address **mixed**



### Send

    boolean TTMail::Send(boolean $force)





* Visibility: **public**


#### Arguments
* $force **boolean**


