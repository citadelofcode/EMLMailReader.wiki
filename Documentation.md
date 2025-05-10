The `EMLMailReader` class exposes several classes to make it easy for users to parse data from email files, and perform necessary actions on them. The various classes exposed are listed below:

| **Name**                                 | **Description**                                                                         |
| ---------------------------------------- | --------------------------------------------------------------------------------------- |
| [MailReader](MailReader)                 | Processes an EML file, and returns the extracted information.                           |
| [RxMailMessage](RxMailMessage)           | A container to store and process information parsed from the EML file.                  |
| [TextEncoding](TextEncoding)             | Exposes methods to decode header strings and MIME part body in the EML file.            |
| [MailAttachment](MailAttachment)         | Exposes properties and methods to represent a single mail attachment from the EML file. |
| [MailAddress](MailAddress)               | A class to represent an email address.                                                  |
| [ContentType](ContentType)               | A class to represent the Content-Type header of a MIME entity.                          |
| [ContentDisposition](ContentDisposition) | A class to represent the Content-Disposition header of a MIME entity.                   |
| [Logger](Logger)                         | A class to manage the configuration and generation of logs during EML file processing.  |

Click on the class names provided above, to view the complete list of `properties` and `instance methods` exposed by each of these classes.

Apart from these classes, the library also uses some enumerations, exceptions and collections while representing the data parsed from the EML file. These entities are listed below:

| **Name**                                    | **Description**                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------------ |
| [Custom Enumerations](Custom-Enumerations) | Enumerations to record different options available for parsing.                |
| [Custom Exceptions](Custom-Exceptions)     | Exceptions to report error scenarios that might occur during EML file parsing. |
| [Custom Collections](Custom-Collections)   | Collections to hold a set of items of a single composite type.                 |

To use any of the above exposed classes, enumerations or collections, use need to first import them from the `EMLMailReader` library as given below.

```python
from EMLMailReader import MailReader, RxMailMessage
```

