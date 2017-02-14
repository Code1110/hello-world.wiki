Welcome to the hello-world wiki!

So kann man das machen:
```sql
select DATEPART(yyyy, '2015-01-13')  -- 2015
select DATEPART(m, '2015-01-13')  -- 01
select DATEPART(d, '2015-01-13')  -- 13
```

Auch C# sollte gehen:
```csharp
using (SqlConnection conn = new SqlConnection("Server=SQL2012-Srv03;Database=evi_Sachware_ZEUS_GLS;Integrated Security=true;"))
{
    conn.Open();
 
    using (SqlCommand command = conn.CreateCommand())
    {
        command.CommandTimeout = 300;
        command.CommandText = sql;
 
        using (SqlDataReader dtr = command.ExecuteReader())
        {
             while (dtr.Read())
             {
                 Console.WriteLine(items[0] + " " + items[1] + " " + items[2] + " " + dtr["Code"] + " " + dtr[items[1]]);
             }
        }
    }
}
```