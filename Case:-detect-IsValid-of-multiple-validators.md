## In ViewModel
```C#
public class YourViewModel
{
    // you can combine several validators into a group to make a binding to one object in the UI
    public ValidatorGroup Validators => ValidatorGroup.Build()
        .Include(UserName)
        .Include(Email)
        .Include(BirthDate)
        .Include(AgeWorkExperience)
        .Include(BodyWeight);

    public Validator<string> UserName => Validator<string>.Build()
        .UsingTextLimit(2, 15)
        .UsingRequired();

    public Validator<string> Email => Validator<string>.Build()
        .UsingRule(x => !x.Contains(' '), "Email must not contain spaces.")
        .UsingRule(x => MailAddress.TryCreate(x, out _), "Invalid email")
        .UsingRequired();

    public Validator<DateTime?> BirthDate => Validator<DateTime?>.Build()
        .UsingLimitations(DateTime.MinValue, DateTime.Now);

    public Validator<int?> AgeWorkExperience => Validator<int?>.Build()
        .UsingRequired();

    public Validator<float?> BodyWeight => Validator<float?>.Build()
        .UsingLimitations(0, 1000);
}
```

## In XAML
```XAML
<?xml version="1.0" encoding="utf-8" ?>
<ContentPage xmlns="http://schemas.microsoft.com/dotnet/2021/maui"
             xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
             x:Class="Sampl.Views.TestPage">
   <!--some controls-->
   <Button Text="Accept"
           IsEnabled="{Binding Validators.IsValid}"/>
</ContentPage>
```
The "Accept" button will be active only if all validators contains IsValid as True.