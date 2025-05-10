Given below are the custom exceptions exposed by the library.

## InvalidEncodingError

This error is thrown by a method when an encoding algorithm that is not supported by the library is encountered in an EML file. The list of algorithms supported are:

- Base64
- Quoted Printable
- 7 bit
- 8 bit

These algorithms are exposed by the custom enumeration - [TransferEncoding](Custom-Enumerations#TransferEncoding).

## FileMissingError

This error is thrown by a method when no file is available at the given folder path on the file system.

## IncompleteHeaderError

This error is thrown by [MailReader](MailReader) when it encounters a multi-line header value with incorrect syntax. In this case, the library will not be able to differentiate between the end of the current header and start of the next header value.

## FolderNotAvailableError

This error is thrown by a method when the folder referred by the given path does not exist on the file system.