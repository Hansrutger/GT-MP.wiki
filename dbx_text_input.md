## dbx_text_input

### Preview
![](https://i.imgur.com/Mv6H4d9.png)
![](https://i.imgur.com/X7YE4zR.png)

### General Function Structure
Direct from function provided by DBXHandler.cs
```csharp
DBXHandler.ShowDialog(Client player, string dialog_type, string function,
  string title, string text, int buttons, string buttonName1, string buttonNameN,
  bool censored_input, string errorLabel);
```

Alternatively direct event calling
```csharp
API.triggerClientEvent(Client player, string dialog_type, string function,
  string title, string text, int buttons, string buttonName1, string buttonNameN,
  bool censored_input, string errorLabel);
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
- **bool censored_input** (optional): by default this is set to false, if set to true it will censor the input (good for passwords)
- **string errorLabel** (optional): by default this will be empty, if you set it to something it will display a red text under the input field


### Return Values
When the player has clicked on any of the buttons it will trigger a server event by the eventName that you gave above in the parameter "function".
- **int button_clicked**: return value is which button was clicked (0 minimum and 2 maximum)
- **string input_text**: return string of which was inputted by the client


### Example
Result is displayed in the picture above.
```csharp

public SomeClass()
{
   API.onClientEventTrigger += OnClientEventTrigger;
}

public void SomeFunction(Client player)
{
   DBXHandler.ShowDialog(player, "dbx_text_input", "my_function", "My fancy title", 
      "My text that is not too long but still average! A bit longer please okay?",
      2, "first button", "second button", true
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
      
      // This will return the string that was inputted into the input box
      string input_text = args[1].ToString();
   }
}
```