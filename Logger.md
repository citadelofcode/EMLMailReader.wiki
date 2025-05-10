The `Logger` class exposes static methods to configure and enable the generation of logs while processing EML files. 

## Static Methods

The static methods exposed by the `Logger` class are listed below.

| **Name**                                | **Description**                                                        |
| --------------------------------------- | ---------------------------------------------------------------------- |
| [set_configuration](#set_configuration) | Sets the configuration options necessary to enable logging.            |
| [log_entry](#log_entry)                  | Logs a message to the console or to the log file as per configuration. |

### set_configuration

This method sets the configuration necessary to enable the generation of logs during EML processing.

#### Arguments

- **logging_mode** - Denotes the type of logger to be created - `Console`, `File` or `None`. This is a value of type [LoggingMode](Custom-Enumerations#LoggingMode).
- **target_folder** - The directory where the generated log file must be saved. This parameter is required only when the logging mode is `File`. In other case, it has to be an empty string. 

#### Return type

This method returns a `string` value containing the complete path of the log file generated, when the `logging_mode` is `File`. When the type is `Console`, it returns an empty string. 

#### Example

```python
Logger.set_configuration(LoggingMode.CONSOLE, '')

# or

Logger.set_configuration(LoggingMode.FILE, "/target/folder/path")
```

### log_entry

This method logs the given message to the logger created during the processing of EML files.

#### Arguments

- **message** - Message to be logged. This is a value of type `string`.
- **logging_level** - Type of message being logged. It is of type [LoggingLevel](Custom-Enumerations#LoggingLevel).

#### Return type

This method does not return a value.

#### Example

```python
Logger.log_entry("A sample message to be logged", LoggingLevel.INFO)
```
