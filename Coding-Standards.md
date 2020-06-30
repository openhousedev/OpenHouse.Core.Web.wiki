A number of coding standards have been outlined in the documentation below:

[API Standards](#API-Standards)  
[Coding Standards](#Coding-Standards)

## Coding Standards

### Documentation Guidelines

All code should be copiously commented with all relevant information.  

All code changes submitted should adhere to the guidlines as show in the [Application Architecture](https://github.com/openhousedev/OpenHouse.Core.Web/wiki/Application-Architecture) 

All business logic methods should be documented using [XML notation](https://docs.microsoft.com/en-us/dotnet/csharp/codedoc):

```c#
/// <summary>
/// Create action in model
/// </summary>
/// <param name="action">Action object</param>
/// <returns>Newly created action ID</returns>
```

## API Standards

Each API should follow RESTful structure, with the below specification:

* All API endpoint names should follow the application model structure, with names for each object in plural form.


### GET

All GET methods should use the OData Queryable Filter to allow query through [OData URL Querying conventions](https://www.odata.org/documentation/odata-version-3-0/odata-version-3-0-core-protocol/)

`[EnableQuery()]`

Each GET function should follow the below examples:

**/api/Objects**

```c#
// GET: api/Objects
[HttpGet]
[EnableQuery()]
public async Task<ActionResult<IEnumerable<object>>> GetObjects()
{
    return await _context.object.ToListAsync();
}
```

**/api/Objects/{id}**

```c#
// GET: api/Objects/5
[HttpGet("{id}")]
[EnableQuery()]
public async Task<ActionResult<action>> GetObject(int id)
{
    var object = await _context.object.FindAsync(id);

    if (object == null)
    {
        return NotFound();
    }

    return object;
}
```

### PUT

PUT requests should follow the below example:

```c#
// PUT: api/Objects/5
[HttpPut("{id}")]
public async Task<IActionResult> PutObject(int id, object object)
{
    if (id != object.objectId)
    {
        return BadRequest();
    }

    _context.Entry(object).State = EntityState.Modified;

    try
    {
        await _context.SaveChangesAsync();
    }
    catch (DbUpdateConcurrencyException)
    {
        if (!actionExists(id))
        {
            return NotFound();
        }
        else
        {
            throw;
        }
    }

    return NoContent();
}
```

### POST

POST requests should follow the below example:

```c#
// POST: api/Objects
[HttpPost]
public async Task<ActionResult<action>> PostObject(object object)
{
    _context.objects.Add(object);
    await _context.SaveChangesAsync();

    return CreatedAtAction("GetObject", new { id = object.objectId }, object);
}
```

### DELETE

DELETE requests should follow the below example:

```c#
// DELETE: api/Objects/5
[HttpDelete("{id}")]
public async Task<ActionResult<object>> DeleteObject(int id)
{
    var object = await _context.objects.FindAsync(id);
    if (action == null)
    {
        return NotFound();
    }

    _context.action.Remove(object);
    await _context.SaveChangesAsync();

    return object;
}
```