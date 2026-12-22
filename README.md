# Blazor EditForm Validation

Build a robust employee information form with real-time validation using Blazor's `EditForm` component and Blazor components ([TextBox](https://www.syncfusion.com/blazor-components/blazor-textbox), [DatePicker](https://www.syncfusion.com/blazor-components/blazor-datepicker), [NumericTextBox](https://www.syncfusion.com/blazor-components/blazor-numeric-textbox), [RadioButton](https://www.syncfusion.com/blazor-components/blazor-radio-button), [ComboBox](https://www.syncfusion.com/blazor-components/blazor-combobox), [DropDownList](https://www.syncfusion.com/blazor-components/blazor-dropdown-list)). This sample demonstrates best practices for form validation with Data Annotations and server-side validation in a modern Blazor application.

## Overview

This Blazor application provides a complete example of building and validating a form with multiple input types. The Employee Details Form demonstrates:

- **Data Annotations Validation**: Built-in .NET validation attributes (`Required`, `EmailAddress`, `Phone`, `Range`, etc.)
- **Real-time Validation**: Immediate feedback as users fill out the form
- **Blazor Components Integration**: TextBox, DatePicker, NumericTextBox, RadioButton, ComboBox, and DropDownList
- **Responsive Design**: Mobile-friendly Bootstrap grid layout
- **Dynamic Cascading Dropdowns**: City selection updates based on selected country
- **Comprehensive Error Handling**: Validation messages for each field

## Features

- **EditForm with Data Annotations** - Declarative validation using attributes  
- **Multiple Input Types** - Text, email, phone, dates, numbers, and dropdowns
- **Cascading Dropdowns** - City list filtered by selected country  
- **Radio Buttons** - Gender selection with Blazor components  
- **Validation Summary** - Display all validation errors at once  
- **Submit & Reset** - Handle form submissions and data reset

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Blazor_EditForm.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Blazor_EditForm.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## References

- [Online examples](https://blazor.syncfusion.com/demos/)
- [Documentation](https://blazor.syncfusion.com/documentation/getting-started/blazor-server-side-visual-studio)
- [Blog reference](https://www.syncfusion.com/blogs/post/spice-up-your-blazor-editform-with-syncfusion-blazor-components)