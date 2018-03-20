# Accessibility UI Walkthrough for Xamarin Workbooks & Inspector 1.4

* [Download for Windows and macOS](https://developer.xamarin.com/releases/interactive/interactive-1.4/)

* Sample Workbooks to use for testing:
  - [Windows](https://raw.githubusercontent.com/Microsoft/workbooks/master/Tests/Workbooks/Regression/WPF%20Transforms.workbook)
  - [macOS](https://raw.githubusercontent.com/xamarin/Workbooks/master/mac/user-interface/tableview/NSTableView.workbook)

  After opening, run the whole whole workbook to bring up the UI in the agent app in order to prime the _View Inspector_ tab for testing.

## Tab 1: Workbook Surface

The workbook editor surface is an embedded web browser hosting an HTML-and-JavaScript-based UI.

This component is actively being replaced with accessibility in mind, leveraging the Office team's [Fabric UI components](https://developer.microsoft.com/en-us/fabric). As such, it does not make sense to perform testing against the old UI as indicated in screenshots below.

The native UI (WPF on Windows and Cocoa on macOS) workbook outline tree to the left of the workbook editor surface _should_ be tested however.

### Windows

![](Screenshots/Windows/Workbook-Tab.png "Workbook Surface Tab on Windows")

### macOS

![](Screenshots/Mac/Workbook-Tab.png "Workbook Surface Tab on Windows")

## Tab 2: View Inspector

### Windows

![](Screenshots/Windows/View-Inspector-Tab.png "View Inspector Tab on Windows")

### macOS

![](Screenshots/Mac/View-Inspector-Tab.png "View Inspector Tab on macOS")

## Auxiliary Dialogs

All other dialogs and windows in both the macOS and Windows apps should be tested.

### Windows

#### _File → New_:

> ![](Screenshots/Windows/New-Workbook.png "New Workbook")

#### _File → Add Package_:

> ![](Screenshots/Windows/Add-Package.png "Add NuGet Package")

#### _Tools → Preferences_:

> ![](Screenshots/Windows/Preferences.png "Preferences")

#### _Help → About Xamarin Workbooks_:

> ![](Screenshots/Windows/About.png "About Box")

### macOS

#### _File → New_:

> ![](Screenshots/Windows/New-Workbook.png "New Workbook")

#### _File → Add NuGet Package_:

> ![](Screenshots/Windows/Add-Package.png "Add NuGet Package")

#### _Xamarin Workbooks → Preferences_:

> ![](Screenshots/Windows/Preferences.png "Preferences")

#### _Xamarin Workbooks → About Xamarin Workbooks_:

> ![](Screenshots/Windows/About.png "About Box")

## Workbooks Agent Apps: _Do Not Test_

The "agent apps" are external apps that are driven by UI code as authored by an end-user of Workbooks. These app windows do not need any testing since they are not actually part of the Workbooks deliverables.

A tree-hierarchy and "exploded" 3D representation of these windows is the main focus of the _View Inspector_ tab.


> ![](Screenshots/Mac/Agent-App.png "Sample Agent App on macOS")

> ![](Screenshots/Windows/Agent-App.png "Sample Agent App on Windows")