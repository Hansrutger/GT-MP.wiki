## Colors
You are able to change colors from server-side per client which means that one client might not have the same colors in a dialog than another. If you want to set a default color then it's recommended to either change the colors manually in the .js files by looking for the variables under "// Colors" or by changing the colors upon player's connecting (onPlayerConnected). You can of course also change the colors at anytime for a client, just remember that they are reset when the session ends (the player disconnects). Below are functions that are useable from server-side if you want to change the colors by C# functions. All colors are RGBA based.

### Coloring 'dbx_text_input'
```csharp
- static void SetColorTextInput_Background(Client player, int r, int g, int b, int a)
- static void SetColorTextInput_Title(Client player, int r, int g, int b, int a)
- static void SetColorTextInput_Text(Client player, int r, int g, int b, int a)
- static void SetColorTextInput_Box(Client player, int r, int g, int b, int a)
- static void SetColorTextInput_BoxText(Client player, int r, int g, int b, int a)
- static void SetColorTextInput_ButtonText(Client player, int r, int g, int b, int a)
- static void SetColorTextInput_ButtonBackground(Client player, int r, int g, int b, int a)
```

### Coloring 'dbx_text_scroll'
- static void SetColorTextScroll_Background(Client player, int r, int g, int b, int a)
- static void SetColorTextScroll_Title(Client player, int r, int g, int b, int a)
- static void SetColorTextScroll_Text(Client player, int r, int g, int b, int a)
- static void SetColorTextScroll_ScrollArrow(Client player, int r, int g, int b, int a)
- static void SetColorTextScroll_Textfields(Client player, int r, int g, int b, int a)
- static void SetColorTextScroll_ButtonText(Client player, int r, int g, int b, int a)
- static void SetColorTextScroll_ButtonBackground(Client player, int r, int g, int b, int a)

### Coloring 'dbx_option_dropdown'
- static void SetColorOptionDropdown_Background(Client player, int r, int g, int b, int a)
- static void SetColorOptionDropdown_Title(Client player, int r, int g, int b, int a)
- static void SetColorOptionDropdown_Text(Client player, int r, int g, int b, int a)
- static void SetColorOptionDropdown_ScrollArrow(Client player, int r, int g, int b, int a)
- static void SetColorOptionDropdown_Textfields(Client player, int r, int g, int b, int a)
- static void SetColorOptionDropdown_ButtonText(Client player, int r, int g, int b, int a)
- static void SetColorOptionDropdown_ButtonBackground(Client player, int r, int g, int b, int a)

### Coloring 'dbx_option_scroll'
- static void SetColorOptionScroll_Background(Client player, int r, int g, int b, int a)
- static void SetColorOptionScroll_Title(Client player, int r, int g, int b, int a)
- static void SetColorOptionScroll_Text(Client player, int r, int g, int b, int a)
- static void SetColorOptionScroll_ScrollArrow(Client player, int r, int g, int b, int a)
- static void SetColorOptionScroll_Textfields(Client player, int r, int g, int b, int a)
- static void SetColorOptionScroll_ButtonText(Client player, int r, int g, int b, int a)
- static void SetColorOptionScroll_ButtonBackground(Client player, int r, int g, int b, int a)
