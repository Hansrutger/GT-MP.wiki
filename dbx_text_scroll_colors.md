## Colors for dbx_text_scroll
You are able to use custom color schemes from player to player. You are also able to change the colors at any time, for any player, throughout the session. The colors are automatically lost when a player disconnects. You are also able to set default rgba colors by going to 'Text_Scrollbar.js' file and change the variable values there. However, it is better practice to change them from the server side.

### Functions
- SetColorTextScroll_Background(Client player, int r, int g, int b, int a)
- SetColorTextScroll_Title(Client player, int r, int g, int b, int a)
- SetColorTextScroll_Text(Client player, int r, int g, int b, int a)
- SetColorTextScroll_ScrollArrow(Client player, int r, int g, int b, int a)
- SetColorTextScroll_Textfields(Client player, int r, int g, int b, int a)
- SetColorTextScroll_ButtonText(Client player, int r, int g, int b, int a)
- SetColorTextScroll_ButtonBackground(Client player, int r, int g, int b, int a)

### Example
If you want a default value to be set, from the server-side, it is recommended to set the variables when a player connects, for example:
```csharp
public SomeClass()
{
   API.onPlayerFinishedDownload += OnPlayerFinishedDownload;
}

public void OnPlayerFinishedDownload(Client player)
{
   DBXHandler.SetColorTextScroll_Background(player, 255, 0, 0, 255); // will make the background fully red
}
```