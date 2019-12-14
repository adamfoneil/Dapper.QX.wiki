All Dapper.QX methods require an open database connection. Since database connections depend on your specific configuration, there isn't a good way to generalize a concise, easy syntax for this across all applications. This is the reason there's no connection helper in Dapper.QX. That said, I have some suggestions about how to implement connection access in your applications.

# MVC5/Owin
I recommend having a static class called `Connection` with an `Open` method that uses `ConfigurationManager` like this:
```
public static class Connection
{
    public static SqlConnection Open()
    {
        string connectionString = ConfigurationManager.ConnectionStrings["DefaultConnection"].ConnectionString;
        return new SqlConnection(connectionString);
    }
}
```
Now, anywhere in your application, you can use
```
using (var cn = Connection.Open())
{
    // do stuff with connection, including run Dapper.QX queries
}
```