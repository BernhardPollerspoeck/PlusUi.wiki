Navigation is handled through INavigationService. Just call NavigateTo with the generic argument being the Page you want to Navigate to.

```csharp
public class SecondPageViewModel(INavigationService navigationService) : ViewModelBase
{
    public ICommand NavCommand { get; } = new SyncCommand(navigationService.NavigateTo<MainPage>);
}
```