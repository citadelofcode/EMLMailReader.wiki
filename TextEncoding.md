The `TextEncoding` class exposes static methods to perform the following tasks:

- Decodes a `base64` encoded file content to decoded sequence of bytes.
- Decodes a `base64` encoded header value to the corresponding plaintext value.
- Decodes a `quoted-printable` header value to the corresponding plaintext value.

## Static Methods

The static methods exposed by the `TextEncoding` class are listed below.

| **Name**                                  | **Description**                                                                       |
| ----------------------------------------- | ------------------------------------------------------------------------------------- |
| [decode_header](#decode_header)           | Decodes the encoded header value (base64 or quoted-printable) to a sequence of bytes. |
| [decode_base64_file](#decode_base64_file) | Decodes base64 encoded file contents.                                                 |

### decode_header

This static method accepts an encoded header value and returns the decoded `string` value. The header can be encoded in one of the below encodings:

- Quoted Printable
- Base64
- 7 bit
- 8 bit

#### Arguments

- **encoded_string** - The encoded header value to be decoded. This is a `string` value.

#### Return type

Returns the decoded content as a `string` value.

#### Example

```python
encoded_text = "=?utf-8?Q?This string has =3D signs and special characters!?="
decoded_text = TextEncoding.decode_header(encoded_text)
```

### decode_base64_file

This static method accepts a base64 encoded file and decodes the content of the file to plaintext. The decoded contents are returned as a stream of bytes.

#### Arguments

- **file_contents** - Contents of the file to be decoded. This is a `string` value.

#### Return type

Returns the decoded content as a sequence of `bytes`.

#### Example

```python
encoded_file = "encoded_file.txt"
encoded_file_contents = "contents fetched from encoded_file"
decoded_contents = TextEncoding.decode_base64_file(encoded_file_contents)
```
