SuperLinq already supplies a model for each table in the SuperOffice database, but in some cases you could need something more powerful. For example if you want to get join multiple tables in one single result or when [[querying archive providers|Query archive providers]].

Let's say you want to list perform a query on all associates but you also want to know the name of the associate and the company he/she belongs to. The model would then look like this:
```c#
using InfoBridge.SuperLinq.Core.Attributes;
using InfoBridge.SuperLinq.Core.ModelBase;

namespace Example
{
    [TableInfo("associate")]
    public class CustomAssociate : IModel
    {
        [ColumnInfo("associate_id")]
        public int AssociateId { get; set; }

        [ColumnInfo("name")]
        public string Name { get; set; }

        [ColumnInfo("person_id")]
        public int PersonId { get; set; }

        [ColumnInfo("person_id.firstname")]
        public string FirstName { get; set; }

        [ColumnInfo("person_id.lastname")]
        public string LastName { get; set; }

        [ColumnInfo("person_id.contact_id.name")]
        public string CompanyName { get; set; }
    }
}
```

The query to fetch an associate by a certain person id will look like this:
```c#
    CustomAssociate associate = new Queryable<CustomAssociate>().FirstOrDefault(x => x.PersonId == 10);
```

## Custom class requirements
The custom class must be:
* Implementing the interface InfoBridge.SuperLinq.Core.ModelBase.IModel
* Public
* Decorated with the attribute InfoBridge.SuperLinq.Core.Attributes.TableInfo which specifies the database name of the table
* Having at least one property with public get and set, decorated with InfoBridge.SuperLinq.Core.Attributes.ColumnInfo which specifies the database name of column.

## Joins in columns
Using the dot syntax (known from ejScript/CRMScript) you can let NetServer automatically create joins between tables. The example above demonstrates the use of the dotsyntax to join the associate table to the person table and the person table to the contact table by using the foreign keys.

Here we join the associate table by the foreign key 'person_id' to the person table and we use the column 'lastname' from the person table:
```c#
[ColumnInfo("person_id.firstname")]
public string FirstName { get; set; }
```
And here the person table is joined to the contact table and the name column of the contact table is used:
```c#
[ColumnInfo("person_id.contact_id.name")]
public string CompanyName { get; set; }
```

## Data types
SuperOffice data types should be mapped to .NET types according to the following table:

| SuperOffice | .NET |
| --- | --- |
| Blob | byte[]  |
| Date/DateTime  | DateTime  |
| Double | double  |
| int| int |
| short  | int |
| string | string |
| uint | int |
| ushort | int |