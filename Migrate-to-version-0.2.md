Version 0.2 has a revolutionary change and is incompatible with version 0.1.

### The abstract class whose name begins with the prefix "TlAbs" has been changed to the interface with the prefix "I"

v.1

``` C#
public delegate void UpdateHandler(TlAbsUpdates update);
```

v.2

``` C#
public delegate void UpdateHandler(IUpdates update);
```

### The prefix "Tl" from the request entities was deleted
v.1

``` C#
var config = new TlRequestInvokeWithLayer
```

v.2

``` C#
var request = new RequestInvokeWithLayer
```

### The TlMethod class is changed to the generic interface TRequest <TResult>, where TResult is the result type of the request
``` C#
public interface IRequest<TResult> : IRequest, IObject
{
}
