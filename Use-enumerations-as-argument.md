In this page you will find information regarding the usage of enumerations with InterAppConnector and in particolar 

- what is the difference between aliases declared in a property and an aliases declared in an enumeration
- how to define an alias in an enumeration
- an example that shows how to use it

# Enumerations in InterAppConnector

Sometimes you may need to use enumerations in your code and you need that a user assigns a value to it in the arguments. InterAppConnector supports this type and checks if the value inserted by the user belongs to that enumeration. In order to determine the value that can be assigned to the arguments, the library reads all the fields defined in the enumeration and checks if there is a match between the value defined by the user and a fields in the enumeration. If the match exists, the value is assigned to the property, otherwise it raises an `ArgumentException` exception.

Let's assume that you want to create an enumeration type called `Gender` and you want to define two fields, `Male` and `Female`. First of all you need to create the enumeration type as usual and define the fields. In this case you can write

```csharp
public enum Gender
{
    Male,
    Female
}
```

Then, you can create the property in your data model class that defines the arguments that can be passed to the application. In this case you can write something like the code below 

```csharp
public Gender Gender {get; set;}
```

If you want to set a value to this argument, you can use the name of the field or its numeric representation. In this case the value that can be assigned to `gender` are `male`, `female`, `0` or `1`. If you assign different values than the ones arleady specified, you will receive an error, and in particular an `ArgumentException` exception in the case you use it in batch mode.

Actually, flag values are not supported properly and they will be supported in a future version.

# Attributes supported for enumeration fields

The values that you can assign for enumeration types are described in the help command, so it is suggested to write a description for these values in order to help the use to use the values properly. You can also define more values supported in the enumeration.

InterAppConnector supports different attributes that you can define directly in the enumeration fields.

Supported attributes are:

- Alias
- Description
- ExcludeItemFromCommand

## Alias

Alias attribute in an enumeration field works as the Alias attribute defined for arguments. But unlike arguments, alias in enumeration change the value defined in the argument, not the argument itself.

You can use this attribute in argument and values at the same time.

For example, let's assume that you have the enumeration type defined above, `Gender`, and you want that the use can assign `m` or `f` instead of `male` or `female`. This code snippet shows how to do this.

```csharp
public enum Gender
{
    [Alias("m")]
    Male,

    [Alias("f")]
    Female
}
```

## Description

Description attribute in an enumeration field works as the Description attribute defined for arguments.

You can use this attribute in argument and values at the same time.

For example, let's assume that you have the enumeration type defined above, `Gender`, and you want that the use can assign `m` or `f` instead of `male` or `female`. This code snippet shows how to do this.

```csharp
public enum Gender
{
    [Description("The gender of the person is male")]
    Male,

    [Description("The gender of the person is female")]
    Female
}
```

## ExcludeItemFromCommand

ExcludeItemFromCommand attribute in an enumeration field works as the ExcludeItemFromCommand attribute defined for arguments. Use it when you don't want to use a field as a value for your argument

# Example

In this example, you are creating a simple user management application that has two commands

- `CreateUserCommand`
- `DeleteUserCommand`

These commands have two arguments:

- usercode : contains the user code. This argument is mandatory for both commands
- name : contains the user name. This argument is mandatory in user creation and mandatory in user deletion.

For this example you are using Visual Studio 2022 and you are creating:

- A project library that contains the commands and a file containing the arguments necessary to run the application
- A console application that will be used to call the command via cli

For this example it is assumed that you have learned [what is a command and how to implement it](https://github.com/interappconnectorproject/interappconnector/wiki/Command-basics). Moreover, note that it is the same of the previous pages with the addition of the enumeration. Even if the enumeration is not used in the commands, it can be useful in order to understand how enumeration works.

Follow these steps to complete this example:

1. Open Visual Studio, create a blank solution and name it UserManager. Choose the language version (.NET 6 or above) and choose a location for your solution (for example C:\SampleProjects)
2. Create a new library project and call it UserManager.Library. Then follow the steps below to complete the class library

    1. Add the InterAppConnector library as project reference
    2. Add two files to the project and call it UserManagerDataModel.cs and Gender.cs. Replace the content of the Gender.cs file with the code below

        ```csharp
        using InterAppConnector.Attributes;
        using System.ComponentModel;

        namespace UserManager.Library
        {
            public enum Gender
            {
                [Alias("m")]
                [Description("The gender of the person is male")]
                Male,

                [Alias("f")]
                [Description("The gender of the person is female")]
                Female,

                [ExcludeItemFromCommand]
                Undefined
            }
        }
        ```    

    3. Replace the content of UserManagerDataModel.cs with the code below

        ```csharp
        namespace UserManager.Library
        {
            public class UserManagerDataModel
            {
                public string UserCode { get; set; } = string.Empty;
                public string FileLocation { get; set; } = string.Empty;
                public string Name { get; set; }
            }
        }
        ```

    4. Rename Class1.cs to CreateUserCommand.cs and create a new file called DeleteUserCommand.cs. Change the visibility in the classes from internal to public
    5. Replace the content of UserManagerDataModel.cs with the code below

        ```csharp
        using InterAppConnector.Attributes;

        namespace UserManager.Library
        {
            public class UserManagerDataModel
            {
                public string UserCode { get; set; } = string.Empty;
                public string FileLocation { get; set; } = string.Empty;
                
                public Gender? Gender { get; set; }

                [MandatoryForCommand(typeof(CreateUserCommand))]
                public string Name { get; set; }
            }
        }
        ```

    6. Replace the content of CreateUserCommand.cs with the code below

        ```csharp
        using InterAppConnector;
        using InterAppConnector.Attributes;
        using InterAppConnector.Interfaces;
        using System.Text.RegularExpressions;

        namespace UserManager.Library
        {
            [Command("create", Description = "Create a user in a file")]
            public class CreateUserCommand : ICommand<UserManagerDataModel>
            {
                public string Main(UserManagerDataModel arguments)
                {
                    string message = "";
                    bool userAlreadyExists = false;

                    if (Regex.IsMatch(arguments.UserCode, @"^[a-z0-9]+$", RegexOptions.IgnoreCase, TimeSpan.FromMilliseconds(1000))
                        && Regex.IsMatch(arguments.Name, @"^[a-z ]+$", RegexOptions.IgnoreCase, TimeSpan.FromMilliseconds(1000)))
                    {
                        if (File.Exists(arguments.FileLocation))
                        {
                            List<string> userList = new List<string>(File.ReadLines(arguments.FileLocation));
                            int rowsFound = (from item in userList
                                            where item.ToLower().StartsWith(arguments.UserCode.ToLower() + ",")
                                            select item).Count();

                            if (rowsFound > 0)
                            {
                                userAlreadyExists = true;
                            }
                        }

                        if (userAlreadyExists)
                        {
                            message = CommandOutput.Warning("The user code already exists. No row was added");
                        }
                        else
                        {
                            File.AppendAllText(arguments.FileLocation, arguments.UserCode.Trim() + "," + arguments.Name + Environment.NewLine);
                            message = CommandOutput.Ok("The user was added to the list");
                        }
                    }
                    else
                    {
                        message = CommandOutput.Error("The user code or the name contains invalid characters.\nPossible causes:\n-user code contain other characters than letter and numbers\n-name contains other characters other than letters and spaces");
                    }

                    return message;
                }
            }
        }
        ```

    7. Replace the content of DeleteUserCommand.cs with the code below

        ```csharp
        using InterAppConnector;
        using InterAppConnector.Attributes;
        using InterAppConnector.Interfaces;
        using System.Text.RegularExpressions;

        namespace UserManager.Library
        {
            [Command("delete", Description = "Delete a user in a file")]
            public class DeleteUserCommand : ICommand<UserManagerDataModel>
            {
                public string Main(UserManagerDataModel arguments)
                {
                    string message = "";

                    if (Regex.IsMatch(arguments.UserCode, @"^[a-z0-9]+$", RegexOptions.IgnoreCase, TimeSpan.FromMilliseconds(1000)))
                    {
                        if (File.Exists(arguments.FileLocation))
                        {
                            string name = "";
                            bool isNameValid = true;
                            List<string> userList = new List<string>(File.ReadLines(arguments.FileLocation));
                            List<string> rowsFound = new List<string>();

                            if (!string.IsNullOrEmpty(arguments.Name))
                            {                    
                                if (Regex.IsMatch(arguments.Name, @"^[a-z ]+$", RegexOptions.IgnoreCase, TimeSpan.FromMilliseconds(1000)))
                                {
                                    name = arguments.Name;
                                    rowsFound = (from item in userList
                                                where item.ToLower() == arguments.UserCode.ToLower() + "," + name.ToLower()
                                                select item).ToList();
                                }
                                else
                                {
                                    isNameValid = false;
                                }
                            }
                            else
                            {
                                rowsFound = (from item in userList
                                            where item.ToLower().StartsWith(arguments.UserCode.ToLower() + ",")
                                            select item).ToList();
                            }

                            if (isNameValid)
                            {
                                
                                if (rowsFound.Count > 0)
                                {
                                    userList.Remove(rowsFound[0]);
                                    File.WriteAllLines(arguments.FileLocation, userList);
                                    message = CommandOutput.Ok("User deleted successfully");
                                }
                                else
                                {
                                    message = CommandOutput.Warning("The user does not exist. No rows was deleted");
                                }
                            }
                            else
                            {
                                message = CommandOutput.Error("The name contains invalid characters. Only letters and spaces are allowed");
                            }

                        }
                        else
                        {
                            message = CommandOutput.Error("The file does not exist");
                        }
                    }
                    else
                    {
                        message = CommandOutput.Error("The user code contains invalid characters. Only letters and numbers are allowed");
                    }

                    return message;
                }
            }
        }
        ```

3. Create a new console application project and name it UserManager.CLI. Then follow the steps below to complete the console application:

    1. Add the InterAppConnector library as project reference
    2. Add the UserManager.Library project as project reference
    3. Replace the content of Program.cs with the code below (`CommandManager` and `InterAppConnector` are explained in detail in [Integration with console applications]() page)

        ```csharp
        using InterAppConnector;
        using UserManager.Library;

        namespace UserManager.CLI
        {
            public class Program
            {
                static void Main(string[] args)
                {
                    CommandManager commandManager = new CommandManager();
                    commandManager.AddCommand<CreateUserCommand, UserManagerDataModel>()
                        .AddCommand<DeleteUserCommand, UserManagerDataModel>();

                    InterAppCommunication interAppCommunication = new InterAppCommunication(commandManager);
                    interAppCommunication.ExecuteAsInteractiveCLI(args);
                }
            }
        }
        ``` 
4. Build the solution (you can leave the debug mode if you want)
5. Open the Command Prompt and go to the location of the executable. For instance, if you have placed your solution in C:\SampleProjects you can go to the executable by typing the above command

    ```bash
    cd C:\SampleProjects\UserManager\UserManager.CLI\bin\Debug\net6.0
    ```
    
6. Type the executable name with the extension (for instance UserManager.CLI.exe). You should see an output similar to the one below

    ```bash
    ---------------------------------------------------------------------------------

    UserManager.CLI 1.0.0.0

    ---------------------------------------------------------------------------------

    Available actions:

    - create
    Create a user in a file
            -usercode (required) : No description provided
            -gender (optional) : No description provided
            Accepted values for this parameter:
                    m (0) : The gender of the person is male
                    f (1) : The gender of the person is female
            -name (required) : No description provided

    - delete
    Delete a user in a file
            -usercode (required) : No description provided
            -gender (optional) : No description provided
            Accepted values for this parameter:
                    m (0) : The gender of the person is male
                    f (1) : The gender of the person is female
            -name (optional) : No description provided
    ```

    As you can see the argument `name` is mandatory for the `create` command and optional for the `delete` one. Ignore the parameter description for the moment 

7. Create a new user and try to not define the name. For instance, type UserManager.CLI.exe create -usercode john -filelocation ".\users.csv". You should see this error

     ```bash
    [22/10/2023 17:19:45] ERROR (3) : Cannot execute the selected action because some mandatory parameters are missing. Missing parameters: name
    - create
    Create a user in a file
            -usercode (required) : No description provided
            -gender (optional) : No description provided
            Accepted values for this parameter:
                    m (0) : The gender of the person is male
                    f (1) : The gender of the person is female
            -name (required) : No description provided
    ```

8. Now type all required parameters with a wrong value in the `gender` parameter (for instance type UserManager.CLI.exe create -usercode john -filelocation ".\users.csv" -name John -gender c). You should see an error message like the message below

    ```bash
    [22/10/2023 17:31:27] ERROR (3) : The value provided in parameter gender is not acceptable. Please provide a new value (Parameter 'gender')
    ```

9. Now type all required parameters with a correct value in the `gender` parameter (for instance type UserManager.CLI.exe create -usercode john -filelocation ".\users.csv" -name John -gender m). You should see a success message like the message below

     ```bash
    [22/10/2023 17:31:27] SUCCESS (0) : The user was added to the list
    ```

10. Now let's try to delete the user without using the optional parameter. Type UserManager.CLI.exe delete -usercode john -filelocation ".\users.csv" and press enter. You should see a message like the one below

    ```bash
    [22/10/2023 19:47:50] SUCCESS (0) : User deleted successfully
    ```