```csharp
public class MainPage(MainViewModel vm) : UiPageElement(vm)
{
    protected override UiElement Build()
    {
        return new VStack(
            new Label()
                .SetText("Hello World !")
                .SetTextSize(50)
                .SetHorizontalAlignment(HorizontalAlignment.Center),
            new Label()
                .BindText(nameof(vm.Count), () => $"I have been clicked {vm.Count} times")
                .SetTextSize(30)
                .SetHorizontalAlignment(HorizontalAlignment.Center),
            new Button()
                .SetText("Click me")
                .SetTextSize(20)
                .SetPadding(new(10,5))
                .SetCommand(vm.CountIncrementCommand)
                .SetHorizontalAlignment(HorizontalAlignment.Center))
            .SetHorizontalAlignment(HorizontalAlignment.Center)
            .SetVerticalAlignment(VerticalAlignment.Center);
    }
}
```

A user presentable Page inherits from UiPageElement. For this to be instanciated the choosen ViewModel witch inherits from ViewModelBase is required. (TODO: link to mvvm explaination).
In order to have some ui you need to override the "Build" method and return the UserInterface