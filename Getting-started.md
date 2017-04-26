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

## Custom models
In certain cases it could be useful to query other tables than those supplied in InfoBridge.SuperLinq.Core.Models, for example for querying custom tables, for efficient querying on multiple tables or for [[querying archive providers|Query archive providers]].

The custom class has the following requirements:
* Implement the interface InfoBridge.SuperLinq.Core.ModelBase.IModel
* Public
* Decorated with the attribute InfoBridge.SuperLinq.Core.Attributes.TableInfo which specifies the database name of the table
* At least one property with public get and set, decorated with InfoBridge.SuperLinq.Core.Attributes.ColumnInfo which specifies the database name of column.

Example, we have a custom Service table called y_equipment with 2 columns: x_name and x_location. The class should then look like this:
```c#
using InfoBridge.SuperLinq.Core.Attributes;
using InfoBridge.SuperLinq.Core.ModelBase;

namespace Example
{
    [TableInfo("y_equipment")]
    public class Equipment : IModel
    {
        [ColumnInfo("id")]
        public int Id { get; set; }

        [ColumnInfo("x_name")]
        public string Name { get; set; }

        [ColumnInfo("x_location")]
        public string Location { get; set; }
    }
}
```

The query to get an equipment with the name 'Printer 01' could then look like this:
```c#
Equipment eq = new Queryable<Equipment>().FirstOrDefault(e => e.Name == "Printer 01");
```
For more information check out [[custom query models|Custom query models]].

## Querying archive providers
SuperLinq will query the dynamic archive provider by default. However, this can be overridden by supplying a archive provider name to the constructor of the InfoBridge.SuperLinq.Core.Queryable class.

Let's say you want to query a selection of persons using the [ContactSelection Archive Provider](https://community.superoffice.com/documentation/sdk/SO.NetServer.Web.Services/html/bf7199fc-a12f-417b-bae9-e4511833ec13.htm). It would just take a simple custom class that implements the IModel interface:
```c#
[TableInfo]
public class ContactSelectionMember : IModel
{
    [ColumnInfo("selectionId")]
    public int SelectionId { get; set; }

    [ColumnInfo("contactId")]
    public int ContactId { get; set; }

    [ColumnInfo("personId")]
    public int PersonId { get; set; }

    [ColumnInfo("name")]
    public string CompanyName { get; set; }

    [ColumnInfo("firstName")]
    public string FirstName { get; set; }

    [ColumnInfo("lastName")]
    public string LastName { get; set; }
}
```
A new Queryable instance can then be created by supplying the name of the archive provider _ContactSelection_:
```c#
List<ContactSelectionMember> members = new Queryable<ContactSelectionMember>("ContactSelection")
    .Where(where => where.SelectionId == 488)
    .ToList();
```

For more information check out [[querying archive providers|Query archive providers]].