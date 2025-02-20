```csharp
public class MainPage(MainViewModel vm) : UiPageElement(vm)
{
    protected override UiElement Build()
    {
        //return the Ui here
    }
}
```

A user presentable Page inherits from UiPageElement. For this to be instanciated the choosen ViewModel witch inherits from ViewModelBase is required. (TODO: link to mvvm explaination).
In order to have some ui you need to override the "Build" method and return the UserInterface