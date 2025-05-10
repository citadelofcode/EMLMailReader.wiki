The `ContentType` class exposes properties to hold content type related data for an attachment i.e., media type of the file, charset supported etc. By default an instance of this class holds `text/plain` as its media type until it is over-ridden by user calling the [parse](#parse) method.

## Properties

The properties exposes by the `ContentType` class are listed below.

| **Name**  | **Description**                                                         |
| --------- | ----------------------------------------------------------------------- |
| MediaType | Contains the media type and sub-type of the MIME entity.                |
| Charset   | Contains the character set of the MIME entity.                          |
| Boundary  | Contains the boundary value used to separate `multipart` MIME entities. |
| Name      | Contains the name of the MIME entity.                                   |

## Instance Methods

The methods exposed by the `ContentType` class are listed below.

| **Name**        | **Description**                                        |
| --------------- | ------------------------------------------------------ |
| [parse](#parse) | Parses the given string into a `ContentType` instance. |

### parse

This method parses the given value and stores them as data in the current `ContentType` instance.

#### Arguments

- **ContentTypeString** - The `string` value to be parsed into data that will be stored in the current instance.

#### Return type

This method does not return a value.

#### Example

```python
content_type = ContentType()
content_type.parse("text/html; charset=utf-8")
print(content_type.MediaType)
```
