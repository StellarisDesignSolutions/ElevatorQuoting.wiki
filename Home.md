Welcome to the ElevatorQuoting wiki!

The Elevator Quoting project is intended to showcase the potential of Solution Architecture.  It is the first piece of software being developed by Stellaris Design Solutions.  This project will lay out the framework for future solution packages.

Initial builds of this software will enable rapid quoting iterations, and will improve the ability of salespeople to provide accurate information to the (potential) end customer, regardless of their experience or seniority with the company (Stellaris' Customer).  The quotes that are generated, will be stored in a Microsoft Access database, and can be recalled and modified as required.  Subsequent builds will incorporate drawing outputs as a starting point for designers.  This not only reduces turn-around time for the design phase, but also reduces any potential back-and-forth between sales and design.

In this wiki, you will find references to coding standards and other troubleshooting/reference material.

# Project Standards
Here you will find Stellaris standards for various project elements. These include C# coding practices, database creation and storage, and others as they arise.
## C#
### Control Naming Conventions
| Command | Description | Naming Convention |
| --- | --- | --- |
| Label | Provides run-time information or descriptive text for a control | <strong>label</strong><em>description</em> |
| TextBox | Enables the user to enter text, and provides multiline editing and password character masking | <strong>textbox</strong><em>description</em> |
| DateTimePicker | Enables the user to select a sate and time, and to display that date and time in a specified format | <strong>dtp</strong><em>description</em> |
| Button | Raises an event when the user clicks it | <strong>button</strong><em>description</em> |
|  |  | <strong></strong><em>description</em> |
|  |  | <strong></strong><em>description</em> |
|  |  | <strong></strong><em>description</em> |
|  |  | <strong></strong><em>description</em> |
|  |  | <strong></strong><em>description</em> |


# Released Versions
TBD

# Errors and Fixes
Some errors that have been encountered, and available fixes
## SQL Errors
> 'The 'Microsoft.ACE.OLEDB.12.0' provider is not registered on the local machine.'

This error will occur if you are trying to access a Microsoft Access Database and the _Microsoft Access Database Engine_ is not installed.  The download for this is located [here](https://www.microsoft.com/en-us/download/confirmation.aspx?id=13255), and the solution was found on Stack Overflow [here](https://stackoverflow.com/questions/6649363/microsoft-ace-oledb-12-0-provider-is-not-registered-on-the-local-machine).