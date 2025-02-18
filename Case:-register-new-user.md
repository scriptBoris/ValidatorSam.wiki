# View model
```C#
using ValidatorSam;

public class RegisterViewModel
{
    public Validator<string> Email => Validator<string>.Build()
        .UsingRule(x => MailAddress.TryCreate(x, out _), "No valid email")
        .UsingRule(x => !x.Contains(' '), "Don't use spaces in email")
        .UsingRequired();

    public Validator<int?> UserAge => Validator<int?>.Build()
        .UsingRule(x => x >= 18, "User must be of legal age")
        .UsingLimitations(0, 100);

    public Validator<string> Login => Validator<string>.Build()
        .UsingRule(x=> !x.Contains(' '), "Don't use spaces in login")
        .UsingTextLimit(0, 20)
        .UsingRequired();

    public Validator<string> Password => Validator<string>.Build()
        .UsingRule(x => !x.Contains(' '), "Don't use spaces in password")
        .UsingRequired();

    public ICommand CommandRegister => new Command(() =>
    {
        // And you will invoke this code for get validator result and invalid fields
        if (!Validator.GetAll(this).TryCheckSuccess(out var invalids))
        {
            var errors = invalids.Select(x => $"Field \"{x.Name}\": {x.TextError}");
            string msg = string.Join('\n', errors);
            DisplayAlert(msg, "Fail");
            return;
        }

        var model = new
        {
            Email = Email.Value,
            UserAge = UserAge.Value,
            Login = Login.Value,
            Password = Password.Value,
        };
        string json = JsonSerializer.Serialize(model);
        DisplayAlert($"You have successfully register!\n" + json);
    });
}
```

# View
```XAML
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="SampleApp.RegisterPage"
             Title="Registration">
  <VerticalStackLayout>
    <Entry Text="{Binding Email.RawValue}"/>
    <Label Text="{Binding Email.TextError}" />

    <Entry Text="{Binding UserAge.RawValue}"/>
    <Label Text="{Binding UserAge.TextError}" />

    <Entry Text="{Binding Login.RawValue}"/>
    <Label Text="{Binding Login.TextError}" />

    <Entry Text="{Binding Password.RawValue}"/>
    <Label Text="{Binding Password.TextError}" />

    <Button Text="Accept"
            Command="{Binding CommandRegister}" />
  </VerticalStackLayout>
</ContentPage>
```