This Example shows how to create and apply styles.

### As first task the application needs to know about the style to use. Register this right after UsePlusUi
```csharp
var builder = Host.CreateApplicationBuilder(args);
builder.UsePlusUi<MainPage>();
builder.StylePlusUi<DefaultStyle>();
```

### DefaultStyle has to implement IApplicationStyle

The styles here work as follows:
- The first one applies to every label at any time
- The second and thirs ones apply to the application running in dark or light mode
- The last one shows how to define custom themes. There can be a infinite amount of themes.
```csharp
public class DefaultStyle : IApplicationStyle
{
    public void ConfigureStyle(Style style)
    {
        style
            .AddStyle<Label>(element => element
                .SetTextColor(SKColors.Red))

            .AddStyle<Label>(Theme.Light, element => element
                .SetTextSize(30))
            .AddStyle<Label>(Theme.Dark, element => element
                .SetTextSize(40))

            .AddStyle<Label>("Blue", element => element
                .SetTextSize(50));

    }
}
```

### The Sample here shows how to set the application wide theme

Just get the IThemeService and call SetTheme with either a Theme value or any string.
Note: if a theme is not found, there will be no theme used then.
```csharp
public class MainViewModel(IThemeService themeService) : ViewModelBase
{
    public ICommand ThemeCommand { get; } = new SyncCommand((p) =>
        {
            if (p is Theme theme)
            {
                themeService.SetTheme(theme);
            }
            else if (p is string color)
            {
                themeService.SetTheme(color);
            }
        });
}
```
