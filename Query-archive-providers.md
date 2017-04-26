SuperLinq will query the dynamic archive provider by default but this can be overridden so you can specify all archive providers supported by NetServer, found [here](https://community.superoffice.com/documentation/sdk/SO.NetServer.Web.Services/html/33d6146d-b673-4d9a-bddb-21d9e1561e46.htm).

## Example
Let's say you want to query a selection of persons using the [ContactSelection Archive Provider](https://community.superoffice.com/documentation/sdk/SO.NetServer.Web.Services/html/bf7199fc-a12f-417b-bae9-e4511833ec13.htm). It would just take a simple custom class that implements the IModel interface and specifies one or more of the supported columns:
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