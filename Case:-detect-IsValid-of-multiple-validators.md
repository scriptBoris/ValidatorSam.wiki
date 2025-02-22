## ViewModel
```C#
public class YourViewModel
{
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

    public Validator<string> Password => Validator<string>.Build()
        .UsingRequired();

    public Validator<string> PasswordConfirm => Validator<string>.Build()
        .UsingRequired();

    public Validator<bool> IsLicenseAgreement => Validator<bool>.Build()
        .UsingRequired();

    // example
    public ValidatorGroup All => ValidatorGroup.Build()
        .Include(UserName)
        .Include(Email)
        .Include(BirthDate)
        .Include(AgeWorkExperience)
        .Include(BodyWeight)
        .Include(Password)
        .Include(PasswordConfirm)
        .Include(IsLicenseAgreement);
}
```