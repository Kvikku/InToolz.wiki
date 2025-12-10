# Introduction

This feature allows you to bulk rename Intune and Entra content, and update their description property.

The UI contains a data grid and controls to populate the grid with content from Intune and Entra.

Content that remain in the grid will be have their name altered when you initiate the renaming process, if you've selected _Prefix_. You should therefore use the Clear Selected or Clear All buttons to remove content that you do not want to rename.

If you select _Description_ in the dropdown then that property is what is getting updated.

# How to use
1. In the Settings page (gear icon), log in as the tenant you wish to assign content in
2. Open the Renaming page
3. Use the UI to search for or list all content you want to update
4. Remove any content from the data grid that you do not want to update
5. Use the dropdown to select either _Prefix_ og _Description_
  -  If you choose _Prefix_ --> Choose your desired prefix symbol (type of brackets) and keyword to place in the bracket.
6. Click the _Rename_ button. A dialog will appear showing a preview of the changes. Confirm or abort the process


# Planned functionality

Currently, only a prefix with "()", "[]", or "{}" is supported with a keyword between the brackets. Other type of naming conventions (such as suffix) and standards will be added in the future. Feel free to request one!