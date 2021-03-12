## How to use 

#### add package
```
dotnet add package Gravatar
```

#### Code
```csharp

using Gravatar;

public class MyClass{
  public void MyMethod(string email){
     var result = email.ToGravatar();
  }
}
```


