# Pagination

# Paginate class

This class is use for pagination request

```csharp

public class Paginate
{
    /// <summary>
    /// Actual page
    /// </summary>
    [FromQuery]
    public int Page { get; set; } = 1;

    /// <summary>
    /// Quantity by page
    /// </summary>
    [FromQuery]
    public int Qyt { get; set; } = 10;

    /// <summary>
    /// flag order decs or asc
    /// </summary>
    /// 
    [FromQuery]
    public bool OrderByDesc { get; set; }

    /// <summary>
    /// indicate if the results is paginated
    /// </summary>

    [FromQuery]
    public bool NoPaginate { get; set; }
}

```

# PaginationResult

This class represent the result of pagination `PaginationResult<T>` where T is a Item type to response.

```csharp
public class PaginationResult<T>
{
    public int ActualPage { get; set; } = 1;
    public int Qyt { get; set; }
    public int PageTotal { get; set; }
    public int Total { get; set; }
    public virtual IEnumerable<string>? OrderOptions { get; set; }
    public virtual IReadOnlyCollection<T>? Results { get; set; }
}
```