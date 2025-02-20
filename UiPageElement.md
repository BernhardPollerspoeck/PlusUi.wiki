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

In order to have some ui you need to override the "Build" method and return the UserInterface

"Appearing" will be called right after your Ui has been built.

"Disappearing" will be called when leaving the page through navigation.