## dbx_text_scroll

### Preview
![](https://i.imgur.com/bAboJDG.png)

### General Function Structure
Direct from function provided by DBXHandler.cs
```csharp
DBXHandler.ShowDialog(Client player, string dialog_type, string function,
  string title, string text, int buttons, string buttonName1, string buttonNameN,
  string textfieldTxt1, string textfieldTxtN);
```

Alternatively direct event calling
```csharp
API.triggerClientEvent(Client player, string dialog_type, string function,
  string title, string text, int buttons, string buttonName1, string buttonNameN,
  string textfieldTxt1, string textfieldTxtN);
```

### Parameter Explanation
- **Client player**: is the player that will be seeing the dialog
- **string dialog_type**: would be which dialog (look above on the type-list)
- **string function**: this is the eventname that will be sent back to the server-side once the player chooses to press a button
- **string title**: text of the title
- **string text**: text of the main context (below title)
- **int buttons**: to tell how many buttons you wish to have (minimum 1, maximum 3)
- **string buttonName1**: the button text of the first button
- **string buttonNameN**: the button text of the N-th button
- **string textfieldTxt1**: the text of the first textfield in the scrollbar box
- **string textfieldTxtN**: the text of the N-th textfield in the scrollbar box


### Return Values
When the player has clicked on any of the buttons it will trigger a server event by the eventName that you gave above in the parameter "function".
- **int button_clicked**: return value is which button was clicked (0 minimum and 2 maximum)


### Example
Result is displayed in the picture above.
```csharp

public SomeClass()
{
   API.onClientEventTrigger += OnClientEventTrigger;
}

public void SomeFunction(Client player)
{
   DBXHandler.ShowDialog(Client player, "dbx_text_scroll", "my_function", "My fancy title",
      "My text that is not too long but still average or well it's below 99 characters but wait it's not 9",
      3, "Button 1!", "Button 2?", "Button 3...",
      "1",
      "2",
      "3",
      "4",
      "5",
      "6",
      "7",
      "8",
      "9",
      "10",
      "11"
   );
}

public void OnClientEventTrigger(Client player, string eventName, params object[] args)
{
   if (eventName == "my_function")
   {
      // This will return which button was clicked. Since above in ShowDialog(),
      // we declared 3 buttons to be displayed, then it will return either 
      // 0, 1, or 2 depending on which button was clicked
      int button_clicked = Convert.ToInt32(args[0]);
   }
}
```