The `MailAddress` class exposes properties that contains data associated with an email address i.e., display name and email address. Each instance of the class can be associated with a single unique user email.

## Properties

The properties exposed by the `MailAddress` class are listed below.

| **Name**    | **Description**                                               |
| ----------- | ------------------------------------------------------------- |
| DisplayName | Holds the display name of the mail address.                   |
| Email       | Holds the user email address of format `username@domain.com`. |

## Instance Methods

The various methods exposed by the `MailAddress` class are listed below.

| **Name**        | **Description**                                        |
| --------------- | ------------------------------------------------------ |
| [parse](#parse) | Parses the given string into a `MailAddress` instance. |

### parse

This method parses the given string value and converts them to data that is stored into the current instance of `MailAddress`.

#### Arguments

- **MailAddressString** - The `string` value that is parsed and stored in the current instance.

#### Return type

This method does not return a value.

### Example

```python
mail_address = MailAddress();
mail_address.parse("Mahesh Kumaar Balaji <mkbalaji@domain.com>")
print(mail_address.DisplayName)
```
