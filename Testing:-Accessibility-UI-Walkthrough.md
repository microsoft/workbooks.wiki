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

[[Testing/Screenshots/Windows/Workbook-Tab.png]]

### macOS

[[Testing/Screenshots/Mac/Workbook-Tab.png]]

## Tab 2: View Inspector

The property inspector on the right side of the view inspector tab is a component that the Workbooks & Inspector team does not own.

It will receive its own specific accessibility testing outside of the Workbooks & Inspector testing scope.

Eventually, Workbooks & Inspector will inherit any fixes and improvements made to the property inspector as a result of the separate testing pass.

### Windows

[[Testing/Screenshots/Windows/View-Inspector-Tab.png]]

### macOS

[[Testing/Screenshots/Mac/View-Inspector-Tab.png]]

## Auxiliary Dialogs

All other dialogs and windows in both the macOS and Windows apps should be tested.

### Windows

#### _File → New_:

[[Testing/Screenshots/Windows/New-Workbook.png]]

#### _File → Add Package_:

[[Testing/Screenshots/Windows/Add-Package.png]]

#### _Tools → Preferences_:

[[Testing/Screenshots/Windows/Preferences.png]]

#### _Help → About Xamarin Workbooks_:

[[Testing/Screenshots/Windows/About.png]]

### macOS

#### _File → New_:

[[Testing/Screenshots/Windows/New-Workbook.png]]

#### _File → Add NuGet Package_:

[[Testing/Screenshots/Windows/Add-Package.png]]

#### _Xamarin Workbooks → Preferences_:

[[Testing/Screenshots/Windows/Preferences.png]]

#### _Xamarin Workbooks → About Xamarin Workbooks_:

[[Testing/Screenshots/Windows/About.png]]

## Workbooks Agent Apps: _Do Not Test_

The "agent apps" are external apps that are driven by UI code as authored by an end-user of Workbooks. These app windows do not need any testing since they are not actually part of the Workbooks deliverables.

A tree-hierarchy and "exploded" 3D representation of these windows is the main focus of the _View Inspector_ tab.


[[Testing/Screenshots/Mac/Agent-App.png]]

[[Testing/Screenshots/Windows/Agent-App.png]]