This is used by me and my team and work, and we didn't want a public-facing server that could expose the inner workings of our system in the test output.
We didn't really see the URL getting out into the wider world, but best to be safe rather than sorry.
Fortunately, with the wonder that is ASP.NET Core, we can register Authorization middlewares to protect the server from unintended use.

We registered an Azure AD middleware, and thus only company employees in our active directory could view it, and it worked absolutely perfectly. If you weren't authenticated, you were challenged with the azure AD login screen.

If you implement something like this, it's a nice little touch to have a "Hi, name!" message on your page.
You can do this by creating a class that implements `IBDTestCustomHeaderLinksProvider` and registering it in the dependency injection, just like the data store.

```csharp
public class CustomHeaderProvider : IBDTestCustomHeaderLinksProvider
    {
        public IEnumerable<CustomLinkData> GetCustomLinks()
        {
            var name = GetName(); // Some logic you implement to get the user's name

            return new List<CustomLinkData>
            {
                // Null if you don't want a link, otherwise provide a URL instead!
                new CustomLinkData($"Hi, {name}!", null)
            };
        }
    }
```