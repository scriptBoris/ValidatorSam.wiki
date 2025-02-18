Suppose the user tries to close this screen, the OnBackButtonPressed() method is triggered.
It determines whether there are unsaved changes. If so, it displays a abstract dialog

```C#
using ValidatorSam;

public class EditOrderViewModel : BaseViewModel
{
    public Validator<string> Email => Validator<string>.Build()
        .UsingRule(x => MailAddress.TryCreate(x, out _), "No valid email")
        .UsingRule(x => !x.Contains(' '), "Don't use spaces in email")
        .UsingRequired();

    public Validator<string> Address => Validator<string>.Build()
        .UsingRule(x => !x.Contains(' '), "Don't use spaces in password")
        .UsingRequired();

    public Validator<string> PhoneNumber => Validator<string>.Build()
        .UsingRule(// your phone number rule)
        .UsingRequired();

    public Validator<string> Comment => Validator<string>.Build()
        .UsingTextLimit(0, 150);

    public async void OnBackButtonPressed()
    {
        bool wasChanged = false;
        // get validators
        var validators = Validator.GetAll(this);
        foreach (var item in validators)
        {
            if (!item.IsEnabled)
                continue;
            
            // check here
            if (item.CheckChanges())
            {
                wasChanged = true;
                break;
            }
        }

        if (wasChanged)
        {
            bool sure = await DisplayAlert(
                "Unsaved changes found. Are you sure you want to revert?",
                "I sure",
                "Cancel");
            if (sure)
            {
                await ClosePage();
            }
        }
        else
        {
            await ClosePage();
        }
    }
}
```