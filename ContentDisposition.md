The `ContentDisposition` class exposes properties to keep track of the `Content-Disposition` values of attachments present in an email. Be default, an instance of this class holds a disposition type of `attachment`, until it is overridden by invoking the [parse](#parse) method.

## Properties

The properties exposed by the `ContentDisposition` class are listed below.

| **Name**         | **Purpose**                                               |
| ---------------- | --------------------------------------------------------- |
| DispositionType  | Contains the disposition type of the MIME entity.         |
| FileName         | Contains the file name of the MIME entity.                |
| CreationDate     | Contains the date when the MIME entity was created.       |
| ModificationDate | Contains the date when the MIME entity was last modified. |
| Size             | Contains the size of the MIME entity.                     |

## Instance Methods

The methods exposed by the `ContentDisposition` class are listed below.

| **Name**        | **Description**                                                                      |
| --------------- | ------------------------------------------------------------------------------------ |
| [parse](#parse) | Parses the given string into data to be stored in the `ContentDisposition` instance. |

### parse

This method parses the given value and stores them as data in the current `ContentDisposition` instance.

#### Arguments

- **ContentDispositionString** - The `string` value to be parsed.

#### Return type

This method does not return a value.

#### Example

```python
content_disposition = ContentDisposition()
content_disposition.parse("attachment; filename=\"sample_file.pdf\"; size=1311269; creation-date=\"Fri, 22 Mar 2024 22:52:22 GMT\"; modification-date=\"Fri, 22 Mar 2024 22:52:22 GMT\"")
print(content_disposition.FileName)
```
