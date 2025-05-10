The `MailAttachment` class exposes properties that contain information on attachments present in an EML file. Each instance of the class can be equated to a single attachment in the email.

## Properties

The properties exposed by the `MailAttachment` class are listed below.

| **Name**           | **Description**                                       |
| ------------------ | ----------------------------------------------------- |
| Name               | Contains the name of the attachment.                  |
| ContentType        | Contains the `Content-Type` of the attachment.        |
| ContentDisposition | Contains the `Content-Disposition` of the attachment. |
| Contents           | Contains the contents of the attachment.              |
| ContentID          | Contains the `Content-ID` of the attachment.          |
## Instance Methods

The various methods exposed by `MailAttachment` class are listed below.

| **Name**                      | **Description**                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| [parse_values](#parse_values) | Sets the `MailAttachment` instance properties with the content type, content disposition and content id values accepted as arguments. |

### parse_values

This method sets up the `MailAttachment` instance with the content type, content disposition values accepted as arguments.

#### Arguments

- **contents** - Contents of the attachment. This is a sequence of `bytes`.
- **content_type** - Content type of the attachment. This is a value of type [ContentType](ContentType).
- **content_disposition** - Content Disposition of the attachment. This is of type [ContentDisposition](ContentDisposition).
- **content_id** - Inline `Content-ID` of the attachment. This is of type `string`.

#### Return type

This method does not return a value.
