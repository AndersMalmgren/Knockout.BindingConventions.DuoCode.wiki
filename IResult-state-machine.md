In C# 3.0 and above you can create on the fly state machines using the _yield_ keyword. This is utilized by for example _Linq_.

We use it to create a neat and simple way of creating small work flows for your action methods (Methods bound to buttons).

Here is a simple example of a Action method

```csharp
public IEnumerable<IResult> Save()
{
    var confirm = new ConfirmResult("Proceed?");
    yield return confirm;

    if (confirm.Result == ConfirmResults.Cancel)
        yield break;

    yield return new service.SendCommand(new SaveSomethingCommand(this.something));
}
```

First it will prompt the user and ask if he or she wants to continue. We then check the result, if user selected Cancel we yield break the enumeration and the state machine will exit. If we do not cancel the code will continue to execute and in this case that means that a Send command will be sent.

We do not ship the library with any ready to go IResults. So you need to create these by your own. Here is a simple example of the Confirm result.

```csharp
public abstract class Result : IResult
{
    public virtual void Execute(ResultContext context)
    {
        OnCompleted(this, new ResultCompletionEventArgs());
    }

    protected virtual void OnCompleted(object sender, ResultCompletionEventArgs e)
    {
        if(Completed != null)
            Completed(sender, e);
    }

    public event EventHandler<ResultCompletionEventArgs> Completed;
}

public enum ConfirmResults
{
    Ok = 1,
    Cancel = 2
}

public class ConfirmResult : Result
{
    private readonly string message;
    public ConfirmResults Result { get; private set; }

    public ConfirmResult(string message)
    {
        this.message = message;
    }

    public override void Execute(ResultContext context)
    {
        Result = DuoCode.Dom.Global.window.confirm(message) ? ConfirmResults.Ok : ConfirmResults.Cancel;
        base.Execute(context);
    }
}
```

The important parts are the _Execute_ method and the _Completed_ event which are the two members of the _IResult_ interface. Execute is the method that will execute the behavior of said result. When the Result is done, either async through for example ajax or sync call the _Completed_ event and the library will continue to the next result.