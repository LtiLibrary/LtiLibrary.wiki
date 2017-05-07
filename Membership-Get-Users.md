As a Tool Provider you may want to know if there are other users in the course. If the Tool Consummer supports [Membership Service 1.0](https://www.imsglobal.org/specs/ltimemv1p0) then you can ask it when you [receive](wiki/TP-Launch-Request) an LTI launch request.
 
Add `usings` to your launch handler

    using LtiLibrary.NetCore.Clients;
    using LtiLibrary.NetCore.Lis.v1;

Get the Membership Service URL from the LTI request

    var serviceUrl = ltiRequest.Parameters["custom_context_memberships_url"];

Ask the Tool Consumer for the list of users in the context

                if (!string.IsNullOrEmpty(serviceUrl))
                {
                    using (var client = new HttpClient())
                    {
                        var users =
                            await MembershipClient.GetMembershipAsync(client, serviceUrl, ltiRequest.ConsumerKey,
                                sharedSecret);
                    }
                }

