The `MailReader` class represents a reader instance that can be used to parse an EML file and extract the information contained in the file. It exposes method(s) which can be invoked to perform the parsing.

## Instance Method(s)

| **Name**                | **Description**                                                            |
| ----------------------- | -------------------------------------------------------------------------- |
| [get_email](#get_email) | Accepts an EML file path and returns the information parsed from the file. |

### get_email

This method takes an EML file path as a parameter and returns the information parsed from the file as a `RxMailMessage` object.

#### Return type

 An instance of type [RxMailMessage](RxMailMessage)

#### Example

```python
emlPath: string = 'path_to_eml_file'
reader = MailReader()
message = reader.get_email(emlPath)
```

