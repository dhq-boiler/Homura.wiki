1. Add the following code. For example, use SQLite.

```csharp
using Homura.ORM;

ConnectionManager.SetDefaultConnection("Data Source=C:\anyfilepath.db", typeof(SQLiteConnection));
```

2. Add the following code.(Entity classes) For example in [Sunctum](https://github.com/dhq-boiler/Sunctum).

```csharp
using Homura.ORM.Mapping;
using Sunctum.Domain.Models.Conversion;
using System;
using System.Diagnostics;

[DefaultVersion(typeof(Version_1))]
public class Book : Entry
{
    private Guid _AuthorID;
    private long? _ByteSize;

    [Column("AuthorID", "NUMERIC", 2)]
    [Since(typeof(VersionOrigin))]
    public Guid AuthorID
    {
        [DebuggerStepThrough]
        get
        { return _AuthorID; }
        set { SetProperty(ref _AuthorID, value); }
    }

    [Column("PublishDate", "NUMERIC", 3)]
    [Since(typeof(VersionOrigin))]
    public DateTime? PublishDate { get; internal set; }

    [Column("ByteSize", "INTEGER", 4)]
    [Since(typeof(Version_1))]
    public long? ByteSize
    {
        [DebuggerStepThrough]
        get
        { return _ByteSize; }
        set { SetProperty(ref _ByteSize, value); }
    }
}
```

3. Add the following code. (Data access object classes)

```csharp
internal class BookDao : Dao<Book>
{
	private static readonly Logger s_logger = LogManager.GetCurrentClassLogger();

	public BookDao() : base()
	{ }

	public BookDao(Type entityVersionType) : base(entityVersionType)
	{ }

	protected override Book ToEntity(IDataRecord reader)
	{
		return new Book()
		{
			ID = reader.SafeGetGuid("ID"),
			Title = reader.SafeGetString("Title"),
			AuthorID = reader.SafeGetGuid("AuthorID"),
			PublishDate = reader.SafeGetNullableDateTime("PublishDate"),
			ByteSize = reader.SafeNullableGetLong("ByteSize"),
		};
	}
}
```

3. (Optional) Add the following code.

```csharp
using Homura.ORM.Mapping;
internal class Version_1 : VersionOrigin
{ }

internal class Version_2 : Version_1
{ }

internal class Version_3 : Version_2
{ }

internal class Version_4 : Version_3
{ }
```

```csharp
internal class ChangePlan_Book_VersionOrigin : ChangePlanByTable<Book, VersionOrigin>
{
    public override void CreateTable(IConnection connection)
    {
        BookDao dao = new BookDao(typeof(VersionOrigin));
        dao.CurrentConnection = connection;
        dao.CreateTableIfNotExists();
        ++ModifiedCount;
        dao.CreateIndexIfNotExists();
        ++ModifiedCount;
    }
    public override void DropTable(IConnection connection)
    {
        BookDao dao = new BookDao(typeof(VersionOrigin));
        dao.CurrentConnection = connection;
        dao.DropTable();
        ++ModifiedCount;
    }

    public override void UpgradeToTargetVersion(IConnection connection)
    {
        CreateTable(connection);
    }
}
```

```csharp
using Homura.ORM.Mapping;
using Homura.ORM.Migration;

internal class ChangePlan_VersionOrigin : ChangePlanByVersion<VersionOrigin>
{
    public override IEnumerable<IEntityVersionChangePlan> VersionChangePlanList
    {
        get
        {
            yield return new ChangePlan_Book_VersionOrigin();
        }
    }
}
```

The following code will be executed only once when the app is launched.

```csharp
DataVersionManager dvManager = new DataVersionManager();
dvManager.CurrentConnection = ConnectionManager.DefaultConnection;
dvManager.Mode = VersioningStrategy.ByTick;
dvManager.RegisterChangePlan(new ChangePlan_VersionOrigin());
dvManager.UpgradeToTargetVersion();
```