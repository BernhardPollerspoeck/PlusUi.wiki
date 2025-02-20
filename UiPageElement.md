```csharp
public class MainPage(MainViewModel vm) : UiPageElement(vm)
{
    protected override UiElement Build()
    {
        //return the Ui here
    }
    public override void Appearing()
    {
    }
    public override void Disappearing()
    {
    }
}
```

A user presentable Page inherits from UiPageElement. For this to be instanciated the choosen ViewModel witch inherits from ViewModelBase is required. (TODO: link to mvvm explaination).

- "Build" has to be overridden to return the UserInterface.
- "Appearing"(optional) will be called right after your Ui has been built.
- "Disappearing"(optional) will be called when leaving the page through navigation.