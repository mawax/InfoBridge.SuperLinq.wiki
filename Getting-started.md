##  Installation
In order to get started with SuperLinq simply install the NuGet package in your project:

`install-package InfoBridge.SuperLinq`

SuperLinq only works with the SuperOffice NetServer Services. Setting this up is out of scope for this document so make sure to read the [SuperOffice documentation](https://community.superoffice.com/documentation/sdk/SO.NetServer.Web.Services/html/40bfc55b-ba95-4af2-9f9f-c4eaf92c7299.htm). Note that you do not need to add the NetServer dlls and config file: this is done automatically by the [SuperOffice NetServer Services NuGet package](https://www.nuget.org/packages/SuperOffice.NetServer.Services/) that is referenced by SuperLinq.

After you verified that you have successfully authenticated with the NetServer services you can move on to the next section.

## Query a single table
SuperLinq comes with a class for each table in the SuperOffice database. These classes are located in the namespace InfoBridge.SuperLinq.Core.Models. Each class model is a direct copy of a table in the SuperOffice database with all columns. These models can used to both generate the query and to parse/return the results.

The base for all LINQ queries is the InfoBridge.SuperLinq.Core.Queryable class. By creating a new instance of the Queryable class and specifying a model (table) you can initiate the query building.

In the example below we query the person table and fetch all persons for a company with id '2':

```c#
using InfoBridge.SuperLinq.Core;
using InfoBridge.SuperLinq.Core.Models;

...

List<Person> contactPersons = new Queryable<Person>()
    .Where(person => person.ContactId == 2)
    .ToList();
```

Fetching a single result is done by using Single(), SingleOrDefault(), First() or FirstOrDefault() methods. In the example below we fetch the first result from all companies that are created today with a name that starts with Super:
```c#
Contact contact = new Queryable<Contact>()
    .Where(contact => contact.Registered > DateTime.Now.Date && contact.Name.StartsWith("Super"))
    .OrderByDescending(order => order.Registered)
    .FirstOrDefault();
```
Check out the other [[query examples|Query comparison]].