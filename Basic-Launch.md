First add LtiLibrary to your ASP.NET web site

        Install-Package LtiLibrary.NetCore

Then build your LTI request inside of an Action

        public IActionResult Launch()
        {
            var request = new LtiRequest(LtiConstants.BasicLaunchLtiMessageType);
            request.Url = new Uri("http://lti.tools/test/tp.php");
            request.ConsumerKey = "12345";
            request.ResourceLinkId = "launch";
            request.Signature = request.SubstituteCustomVariablesAndGenerateSignature("secret");
            return View(request);
        }

And finally, create a View that will post the request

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

That's it. Invoke the action, and it will launch the LTI tool!