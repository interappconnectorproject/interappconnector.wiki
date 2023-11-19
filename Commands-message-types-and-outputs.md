# Messages 

The library generates outputs and messages with a common format that can be parsed and evaluated by other software components (it could be a module or an external application). You can also choose to change the way this messages are shown or add actions (for example you can decide to log an error in a database)

In this page you will find information about

- interactive and non-interactive applications
- message format
- message types
- error and status codes
- `CommandOutput` static methods
- An example that uses some messages

# Interactive and non-interactive applications

With this library you can create two application types:

- interactive applications
- non-interactive applications

Interactive applications are called directly by the user, so it is important to have an output that the user can easily understand. For console applications, the library provides an out-of-box user experience that permits to create console applications in just a few lines of code.

By default, the user output in a console application follows this format: 

`[<datetime>] <message_type> (<exit_code>) : <text>`

You can find the variable descriptions in the following table

| Variable       | Description   |
| -------------- | ------------- |
| datetime       | Date and time when the message is generated. It follows the local date and time format configured on the client |
| message_type   | Contains the type for the message. Possibile values are `INFO`, `WARNING`, `ERROR`, `SUCCESS`. For more information about this values, see the **Message types** section available in this page |
| exit_code     | Contains the exit codes of the message. You can find the common status codes in the section **Message types** available in this page. You can define your own exit code  |
| text           | The text contained in the message. If the message is an object, you will see all public properties with their values |

For other project types the library provides methods and events that helps you to manage and retrieve messages and place it wherever you like (a single label, a dialog box, an api and so on). The message should be parsed by another application or a procedure/method in the same project, and it is not intended for direct interaction with the user. The output is a JSON object that has the structure described below 

```json
{
    "MessageStatus": <status_code>,
    "MessageType" : <message_type>,
    "Message" : <json_object>
}
```

| Field          | Type          | Description  | 
| -------------- | ------------- | -----------  |
| MessageStatus  | Integer       | Contains the status of the message. You can find the common status codes in the section **Message types** available in this page|
| MessageType    | String        | Contains the type of the message. It is used by the library for type comparison between the original string and the object type defined in the `CommandResult<ResultType>` object |
| Message        | Object        | The message                      |



# Message types

The InterAppConnector library handles four message types

- informational messages
- warning messages
- error messages
- success messages

If you want to generate a message, you have to use static methods available in `CommandOutput` class. 

## Informational messages

Informational messages give messages to user and should not block the program execution. They are used for example in a long-running operations to give feedbacks to user regarding the status of the operation.

In order to generate informational messages use the command below

```csharp
CommandOutput.Info("Downloading file from repository. Please wait...")
```

In an interactive application, an example of informational message is

`[11/10/2023 23:50:34] INFO (2) : Downloading file from repository. Please wait...`

The same message in a non interactive application generate this JSON object

```json
{
    "MessageStatus": 3,
    "MessageType" : "System.String",
    "Message" : "Downloading file from repository. Please wait..."
}
```

## Warning messages

Warning messages give messages to user when some operations are partially completed and it is not critical from the program execution. It is used for example in an application that cannot generate user prefereces file but the program may continue its execution with the default settings

In order to generate warning messages use the command below

```csharp
CommandOutput.Warning("The user preference file was not generated")
```

In an interactive application, an example of a warning message is

`[11/10/2023 23:50:34] WARNING (1) : The user preference file was not generated`

The same message in a non interactive application generate this JSON object

```json
{
    "MessageStatus": 2,
    "MessageType" : "System.String",
    "Message" : "The user preference file was not generated"
}
```

## Error messages

Error messages give messages to user when some operations are not completed due to a critical error that blocks the program execution. It is used for example in an application that cannot download some file from Internet because the computer is offline

In order to generate error messages use the command below

```csharp
CommandOutput.Error("Error downloading required files. You are offline")
```

In an interactive application, an example of a warning message is

`[11/10/2023 23:50:34] ERROR (3) : Error downloading required files. You are offline`

The same message in a non interactive application generate this JSON object

```json
{
    "MessageStatus": 4,
    "MessageType" : "System.String",
    "Message" : "Error downloading required files. You are offline"
}
```

## Success messages

Success messages give messages to user when some operations are completed successfully and the program execution is finished without errors.

In order to generate success messages use the command below

```csharp
CommandOutput.Ok("The program has been successfully updated")
```

In an interactive application, an example of a success message is

`[11/10/2023 23:50:34] SUCCESS (0) : The program has been successfully updated`

The same message in a non interactive application generate this JSON object

```json
{
    "MessageStatus": 1,
    "MessageType" : "System.String",
    "Message" : "The program has been successfully updated"
}
```

## Message status and exit code

As you can see in the examples above, there is a difference between the exit code returned by the application when the program is closed and the `MessageStatus` field. The differences are described in the table below

| Message Type | MessageStatus value | Exit Code | 
| ------------ | ------------------- | --------- |
| Success      | 1                   | 0         |
| Warning      | 2                   | 1         |
| Info         | 3                   | 2         |
| Error        | 4                   | 3         |

You can create custom exit codes so you can integrations based on this codes

# Example

In this example, you are creating a simple file reader console application that reads the content of the file if exists, otherwise return an error message

For this example you are using Visual Studio 2022 and you are creating:

- A project library that contains the commands
- A console application that will be used to call the command via cli

For this example it is assumed that you have learned [what is a command and how to implement it](https://github.com/interappconnectorproject/interappconnector/wiki/Command-basics)

Follow this steps to complete this example:


1. Open Visual Studio, create a blank solution and name it FileReaderApplication. Choose the language version (.NET 6 or above) and choose a location for your solution (for example C:\SampleProjects)
2. Create a new library project and call it FileReaderApplication.Library. Then follow the steps below to complete the class library

    1. Add the InterAppConnector library as project reference
    2. Rename Class1.cs to ReadCommand.cs
    3. Replace the content of ReadCommand.cs with the code below

        ```csharp
        using InterAppConnector;
        using InterAppConnector.Attributes;
        using InterAppConnector.DataModels;
        using InterAppConnector.Interfaces;

        namespace FileReaderApplication.Library
        {
            [Command("read", Description = "Read the content of the file")]
            public class ReadCommand : ICommand<EmptyDataModel>
            {
                public string Main(EmptyDataModel arguments)
                {
                    string filePath = Path.Combine(Path.GetFullPath("."), "testfile.txt");
                    string output;
                    CommandOutput.Info("Checking if the file " + filePath + " exists");
                    if (File.Exists(filePath))
                    {
                        CommandOutput.Info("The file " + filePath + " exists. Reading its content");
                        output = CommandOutput.Ok(File.ReadAllText(filePath));
                    }
                    else
                    {
                        output = CommandOutput.Error("Cannot read the content of the file in " + filePath + ". File is not accessible or does not exist");
                    }
                    return output;
                }
            }
        }
        ```

3. Create a new console application project and name it FileReaderApplication.CLI. Then follow the steps below to complete the console application:

    1. Add the InterAppConnector library as project reference
    2. Add the FileReaderApplication.Library project as project reference
    3. Replace the content of Program.cs with the code below (`CommandManager` and `InterAppConnector` are explained in detail in [Integration with console applications]() page)

        ```csharp
        using InterAppConnector;
        using FileReaderApplication.Library;
        using InterAppConnector.DataModels;

        namespace FileReaderApplication.CLI
        {
            public class Program
            {
                static void Main(string[] args)
                {
                    CommandManager command = new CommandManager();
                    command.AddCommand<ReadCommand, EmptyDataModel>();

                    InterAppCommunication connector = new InterAppCommunication(command);
                    connector.ExecuteAsInteractiveCLI(args);
                }
            }
        }
        ```    

4. Build the solution (you can leave the debug mode if you want)
5. Open the Command Prompt and go to the location of the executable. For instance, if you have placed your solution in C:\SampleProjects you can go to the executable by typing the above command

    ```bash
    cd C:\SampleProjects\FileReaderApplication\FileReaderApplication.CLI\bin\Debug\net6.0
    ``` 
6. Type the executable name with the extension (for instance FileReaderApplication.CLI.exe). You should see an output similar to the one below

    ```bash
    ------------------------------------------------------------------------------

    FileReaderApplication.CLI 1.0.0.0

    ------------------------------------------------------------------------------

    Available actions:

    - read
    Read the content of the file
    ```

7. Type the executable name with the extension (for instance ReadCommand.CLI.exe) followed by the verb read. You should see an output similar to the one below
    ```bash
    [11/10/2023 23:50:34] INFO (2) : Checking if the file C:\SampleProjects\FileReaderApplication\FileReaderApplication.CLI\bin\Debug\net6.0\testfile.txt exists
    [11/10/2023 23:50:34] ERROR (3) : Cannot read the content of the file in C:\SampleProjects\FileReaderApplication\FileReaderApplication.CLI\bin\Debug\net6.0\testfile.txt. File is not accessible or does not exist
    ```
8. Create the file testfile.txt in the same directory of the executable
9. Write a string in the file created at step 8, for example "This a text inside the file"
10. Retype the ommand describe at step 7. You should see an output similar to the one below
    ```bash
    [11/10/2023 23:50:34] INFO (2) : Checking if the file C:\SampleProjects\FileReaderApplication\FileReaderApplication.CLI\bin\Debug\net6.0\testfile.txt exists
    [11/10/2023 23:50:34] INFO (2) : The file C:\SampleProjects\FileReaderApplication\FileReaderApplication.CLI\bin\Debug\net6.0\testfile.txt exists. Reading its content
    [11/10/2023 23:50:34] SUCCESS (0) : This a text inside the file
    ```



