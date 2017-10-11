## dbx_option_dropdown

### Preview
![](https://i.imgur.com/sS20LmM.png)
![](https://i.imgur.com/duRSMpw.png)

### General Function Structure
Direct from function provided by DBXHandler.cs
```csharp
DBXHandler.ShowDialog(Client player, string dialog_type, string function,
  string title, string text, int buttons, string buttonName1, string buttonNameN,
  string optionTxt1, string optionTxtN);
```

Alternatively direct event calling
```csharp
API.triggerClientEvent(Client player, string dialog_type, string function,
  string title, string text, int buttons, string buttonName1, string buttonNameN,
  string optionTxt1, string optionTxtN);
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
- **string optionTxt1**: the text of the first textfield in the dropdown menu
- **string optionTxtN**: the text of the N-th textfield in the dropdown menu


### Return Values
When the player has clicked on any of the buttons it will trigger a server event by the eventName that you gave above in the parameter "function".
- **int button_clicked**: is which button was clicked (0 minimum and 2 maximum)
- **int selected_field**: is which field (in the dropdown menu) was selected
- **string field_text**: is the text that was selected


### Example
Result is displayed in the picture above.
```csharp

public SomeClass()
{
   API.onClientEventTrigger += OnClientEventTrigger;
}

public void SomeFunction(Client player)
{
    DBXHandler.ShowDialog(player, "dbx_option_dropdown", "my_function", "My fancy title", "My text that is not too long but still average! A bit longer please okay?",
        3, "Durty", "equals", "noob",
        "Option 0",
        "Option 1",
        "Option 2",
        "Option 3",
        "Option 4",
        "Option 5",
        "Option 6",
        "Option 7",
        "Option 8",
        "Option 9",
        "Option 10",
        "Option 11",
        "Option 12",
        "Option 13",
        "Option 14"
    );
}

public void OnClientEventTrigger(Client player, string eventName, params object[] args)
{
   if (eventName == "my_function")
   {
      API.sendChatMessageToPlayer(player, "--- Server side received information:");

      // This will return which button was clicked. Since above in ShowDialog(),
      // we declared 3 buttons to be displayed, then it will return either 
      // 0, 1, or 2 depending on which button was clicked
      API.sendChatMessageToPlayer(player, "Clicked on button index " + Convert.ToInt32(args[0]));

      // This will return which option field you selected in the dropdown menu
      API.sendChatMessageToPlayer(player, "Clicked on textfield index " + Convert.ToInt32(args[1]));

      // Similar to the second argument (args[1]) this will do the same but return its string
      API.sendChatMessageToPlayer(player, "Clicked on textfield text \"" + args[2].ToString() + "\"");
   }
}
```