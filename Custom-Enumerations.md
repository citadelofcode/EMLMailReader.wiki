The custom enumerations exposed by the `EMLMailReader` library are explained below.

## TransferEncoding

This is a custom enumeration that represents different encoding methods supported by the library. The different values exposed by this enumeration are listed below.

| **Name**         | **Value** |
| ---------------- | --------- |
| BASE64           | 1         |
| SEVEN_BIT        | 2         |
| EIGHT_BIT        | 3         |
| QUOTED_PRINTABLE | 4         |

If you want to know more about these encoding methods, refer to the below links.

- [Base64](https://en.wikipedia.org/wiki/Base64)
- [Quoted Printable](https://en.wikipedia.org/wiki/Quoted-printable)

## EntityType

This enumeration denotes the type of entity extracted from the EML file. The possible values are as follows.

| **Name**   | **Value** |
| ---------- | --------- |
| ATTACHMENT | 1         |
| TEXT       | 2         |
| MIME_PART  | 3         |

- `ATTACHMENT` refers to files or images present in the EML file.
- `TEXT` refers to the textual content present inside the EML file.
- `MIME_PART` is used internally during parsing to differentiate between actual files and other entities that act as containers for the actual content.

## DispositionType

This enumeration denotes if an attachment extracted from the EML file was attached to the file or present inline as part of the email body.

| **Name**   | **Value** |
| ---------- | --------- |
| ATTACHMENT | 1         |
| INLINE     | 2         |

- `ATTACHMENT` refers to a file added to the email file.
- `INLINE` refers to files that were present inline as part of email body. An example of this is the logo image you can find in the signature part of an email.

## LoggingLevel

This enumeration exposes the different categories under which messages can be logged.

| **Name** | **Value** |
| -------- | --------- |
| DEBUG    | 1         |
| INFO     | 2         |
| ERROR    | 3         |
| CRITICAL | 4         |

## LoggingMode

This enumeration denotes the different logging modes available while configuring and enabling the `logging` feature.

| **Name** | **Value** |
| -------- | --------- |
| CONSOLE  | 1         |
| FILE     | 2         |
| NONE     | 3         |
