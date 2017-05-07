First add LtiLibrary to your ASP.NET web site

    Install-Package LtiLibrary.NetCore

Add a `using` to your controller

```csharp
    using LtiLibrary.NetCore.Lti.v1;
```

Build your LTI request

```csharp
    public IActionResult Launch()
    {
        var request = new LtiRequest(LtiConstants.BasicLaunchLtiMessageType);
        request.Url = new Uri("http://lti.tools/test/tp.php");
        request.ConsumerKey = "12345";
        request.ResourceLinkId = "launch";
        request.Signature = request.SubstituteCustomVariablesAndGenerateSignature("secret");
        return View(request);
    }
```

And finally, use a View that will cause the user's browser to [post the request](wiki/TP-Basic-Launch) to the Tool Provider

```html
    <!DOCTYPE html>

    <html>
    <head>
        <title>title</title>
    </head>
    <body>
    <div>
        <form id="form" action="@Model.Url" method="post">
            @foreach (var name in Model.Parameters.AllKeys)
            {
                <input type="hidden" name="@name" value="@Model.Parameters[name]" />
            }
        </form>
        <script>
            document.getElementById("form").submit();
        </script>      
    </div>
    </body>
    </html>
```

That's it. Invoke the action, and launch the LTI tool!