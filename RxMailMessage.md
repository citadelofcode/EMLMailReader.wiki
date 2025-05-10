The `RxMailMessage` class represents an email message instance. It exposes properties  to store information parsed from the EML file and methods to perform specific tasks on the extracted information. Each instance of the `RxMailMessage` class can be equated to a single unique EML file.

## Properties

The properties exposed by the `RxMailMessage`class are listed below.

| **Name**                | **Description**                                                    |
| ----------------------- | ------------------------------------------------------------------ |
| From                    | The value in the `From`  section of the email.                     |
| To                      | List of all emails present in the `To` section of the email.       |
| Cc                      | List of all emails present in the `Cc` section of the email.       |
| Bcc                     | List of all emails present in the `Bcc` section of the email.      |
| ReplyTo                 | List of all emails present in the `Reply-To` section of the email. |
| Subject                 | Subject of the email                                               |
| Body                    | Body of the email                                                  |
| ContentType             | Value in the `Content-Type` header of EML file.                    |
| ContentDisposition      | Value in the `Content-Disposition` header of EML file.             |
| ContentTransferEncoding | Value in the `Content-Transfer-Encoding` header of EML file.       |
| Headers                 | A dictionary value containing all other headers.                   |
| MessageID               | `Message-ID` header value.                                         |
| MimeVersion             | `MIME-Version` header value.                                       |
| ContentID               | `Content-ID` header value.                                         |
| Attachments             | List of all the attachments present in the EML file.               |

## Instance Methods

The various instance methods exposed by the class are listed below:

| **Name**                              | **Description**                                                      |
| ------------------------------------- | -------------------------------------------------------------------- |
| [export_as_json](#export_as_json)     | Exposes the data stored in the instance as a JSON object.            |
| [save_attachments](#save_attachments) | Saves the attachments stored in the instance to the given directory. |

### export_as_json

This method exports the data fetched and stored in the instance as a JSON object, which is returned to the user. It does not accept any parameter(s).

#### Return type

Returns a JSON object as a string value.

#### Example

```python
emlPath: string = 'path_to_eml_file'
reader = MailReader()
message = reader.get_email(emlPath)
print(message.export_as_json())
```

### save_attachments

This method saves all the attachments in the email to the given directory. It accepts the target directory path as its only argument.

#### Arguments

- **TargetFolderPath** - The target directory where the attachments have to be saved. This is a value of type `string`.

#### Return type

This method does not return a value. In case of any issues, it throws an error.

#### Example

```python
emlPath: string = 'path_to_eml_file'
reader = MailReader()
message = reader.get_email(emlPath)
message.save_attachments("/target/folder/path")
```