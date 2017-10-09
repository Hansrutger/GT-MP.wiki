## Types and their Subtypes
- Text
  - Scrollbar ('dbx_text_scroll')
  - Plain (not implemented)
- Options
  - Scrollbar (not implemented)

All of them are in the same format: "dbx_type_subtype"


## Usage
In order to display a dialog box all you have to do is to trigger the correct type of dialog box from the server-side through "triggerClientEvent". An example:
```csharp
API.triggerClientEvent(Client player, ...);
```