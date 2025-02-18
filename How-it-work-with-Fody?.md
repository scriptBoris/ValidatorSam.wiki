After building your project, Fody Weaver runs a script that modifies your IL code using the following algorithm:

The script looks for all public properties that use only getter => Validator<T>.Build(). Such as:
```C#
public class SampleViewModel
{
   ...
   public Validator<string> Sample => Validator<string>.Build()
      .UseRule(...)
      .UseRequired();
   ...
}
```

Then modifies it to:
```C#
public class SampleViewModel
{
   private Validator<string> _sampleInstance;

   ...
   public Validator<string> Sample 
   {
      get
      {
         if (_sampleInstance == null)
         {
            _sampleInstance = Validator<string>.Build()
               .UseRule(...)
               .UseRequired();
         }
         return _sampleInstance;
      }
      
   }
   ...
}
```