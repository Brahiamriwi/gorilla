# 🎯 Curso Completo de Preparación - Examen C# + SQL + API REST

## 📚 MÓDULO 1: Fundamentos de C# - Sintaxis

### Parte A: Tipos de Datos y Variables

**Conceptos Clave:**
- `int`, `long`, `double`, `decimal`, `float`
- `string`, `char`, `bool`
- `var` vs tipo explícito
- `const` vs `readonly`
- Nullable types: `int?`, `string?`

---

**Pregunta 1:** ¿Cuál es la salida del siguiente código?
```csharp
int? x = null;
int y = x ?? 10;
Console.WriteLine(y);
```
a) null  
b) 0  
c) 10  
d) Error de compilación

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) 10**

El operador `??` (null-coalescing) devuelve el valor de la izquierda si no es null, de lo contrario devuelve el valor de la derecha. Como `x` es `null`, devuelve `10`.

</details>

---

**Pregunta 2:** ¿Cuál declaración es correcta?
```csharp
a) const string name = GetName();
b) readonly string name = GetName();
c) var name = null;
d) string? name = null;
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: d) string? name = null**

- `const` requiere un valor en tiempo de compilación (no puede llamar métodos)
- `readonly` es válido solo en campos de clase, no en variables locales
- `var` no puede inferir el tipo de `null`
- `string?` es un nullable reference type válido

</details>

---

**Pregunta 3:** ¿Qué imprime?
```csharp
decimal price = 10.5m;
double tax = 1.5;
var total = price + tax;
Console.WriteLine(total.GetType());
```
a) System.Decimal  
b) System.Double  
c) Error de compilación  
d) System.Object

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) Error de compilación**

No se puede sumar `decimal` + `double` implícitamente. Se requiere una conversión explícita: `(decimal)tax` o `(double)price`.

</details>

---

### Parte B: Strings y Operadores

**Conceptos Clave:**
- String interpolation: `$"Hello {name}"`
- Verbatim strings: `@"C:\folder\file"`
- String methods: `.Trim()`, `.Split()`, `.Contains()`, `.Replace()`
- Operadores: `??`, `?.`, `??=`, `is`, `as`

---

**Pregunta 4:** ¿Qué imprime?
```csharp
string text = null;
Console.WriteLine(text?.Length ?? -1);
```
a) null  
b) 0  
c) -1  
d) NullReferenceException

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) -1**

- `text?.Length` evalúa a `null` porque `text` es null (operador null-conditional)
- `null ?? -1` devuelve `-1` (operador null-coalescing)

</details>

---

**Pregunta 5:** ¿Cuál es equivalente?
```csharp
string result = name != null ? name : "Guest";
```
a) `string result = name ?? "Guest";`  
b) `string result = name?.ToString() ?? "Guest";`  
c) Ambas a y b  
d) Ninguna

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) string result = name ?? "Guest"**

El operador `??` es exactamente equivalente al ternario `!= null ? x : y`. La opción b agrega una llamada innecesaria a `.ToString()`.

</details>

---

**Pregunta 6:** ¿Qué imprime?
```csharp
string path = @"C:\Users\Downloads";
Console.WriteLine(path.Length);
```
a) 17  
b) 18  
c) 19  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) 17**

El string verbatim `@""` trata los backslashes como caracteres literales. La cadena tiene exactamente 17 caracteres: `C:\Users\Downloads`

</details>

---

### Parte C: Colecciones

**Conceptos Clave:**
- Arrays: `int[] arr = new int[5];`
- List: `List<T>`, `.Add()`, `.Remove()`, `.Count`
- Dictionary: `Dictionary<TKey, TValue>`
- IEnumerable, ICollection, IList

---

**Pregunta 7:** ¿Qué imprime?
```csharp
var numbers = new List<int> { 1, 2, 3 };
numbers.Add(4);
numbers.Remove(2);
Console.WriteLine(numbers.Count);
```
a) 2  
b) 3  
c) 4  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) 3**

- Inicia con 3 elementos: `{1, 2, 3}`
- `Add(4)` → 4 elementos: `{1, 2, 3, 4}`
- `Remove(2)` elimina el valor `2` → 3 elementos: `{1, 3, 4}`

</details>

---

**Pregunta 8:** ¿Cuál es válido?
```csharp
a) var dict = new Dictionary<string, int> { "a" = 1 };
b) var dict = new Dictionary<string, int> { { "a", 1 } };
c) var dict = new Dictionary<string, int> { ["a"] = 1 };
d) b y c son válidas
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: d) b y c son válidas**

- b) Sintaxis de collection initializer con `Add`
- c) Sintaxis de index initializer (C# 6+)
- a) Es inválida, usa `=` en lugar de `,`

</details>

---

**Pregunta 9:** ¿Qué imprime?
```csharp
int[] arr = { 1, 2, 3 };
Console.WriteLine(arr[^1]);
```
a) 1  
b) 2  
c) 3  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) 3**

El operador `^1` (Index from end) accede al último elemento. `^1` es equivalente a `arr[arr.Length - 1]`.

</details>

---

## 📚 MÓDULO 2: POO (Programación Orientada a Objetos)

### Parte A: Clases y Objetos

**Conceptos Clave:**
- Constructores
- Propiedades: `{ get; set; }`, `{ get; private set; }`
- Métodos
- `this` keyword
- Primary constructors (C# 12)

---

**Pregunta 10:** ¿Qué es correcto?
```csharp
public class Person
{
    public string Name { get; set; }
    public Person(string name) => Name = name;
}
```
a) Sintaxis válida  
b) Error: falta return  
c) Error: falta cuerpo del constructor  
d) Error: => no válido en constructores

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) Sintaxis válida**

Los constructores pueden usar expression body (`=>`) desde C# 7.0 cuando tienen una sola expresión.

</details>

---

**Pregunta 11:** ¿Qué imprime?
```csharp
public class Counter
{
    private int count = 0;
    public void Increment() => count++;
    public int GetCount() => count;
}

var c = new Counter();
c.Increment();
c.Increment();
Console.WriteLine(c.GetCount());
```
a) 0  
b) 1  
c) 2  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) 2**

Se llama `Increment()` dos veces, incrementando `count` de 0 a 1 y de 1 a 2.

</details>

---

**Pregunta 12:** ¿Cuál es válido en C# 12?
```csharp
a) public class Person(string name);
b) public class Person(string name) { }
c) public class Person(string Name) { public string Name = Name; }
d) Todos son válidos
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) public class Person(string name) { }**

Primary constructors en C# 12 requieren un cuerpo de clase (aunque esté vacío). La opción a) no tiene cuerpo y c) tiene sintaxis incorrecta.

</details>

---

### Parte B: Herencia y Polimorfismo

**Conceptos Clave:**
- `virtual`, `override`, `abstract`
- `base` keyword
- `sealed` classes/methods
- Interfaces: `interface IAnimal`

---

**Pregunta 13:** ¿Qué imprime?
```csharp
public class Animal
{
    public virtual string Sound() => "Generic";
}
public class Dog : Animal
{
    public override string Sound() => "Bark";
}

Animal animal = new Dog();
Console.WriteLine(animal.Sound());
```
a) Generic  
b) Bark  
c) Error  
d) null

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) Bark**

Polimorfismo: aunque la variable es de tipo `Animal`, el objeto real es `Dog`, y el método `Sound()` está sobrescrito (`override`).

</details>

---

**Pregunta 14:** ¿Qué es correcto?
```csharp
a) abstract class Animal { abstract void Move(); }
b) abstract class Animal { abstract void Move() { } }
c) abstract class Animal { virtual void Move(); }
d) a es correcto
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: d) a es correcto**

- Los métodos `abstract` no pueden tener cuerpo (`{ }`)
- Los métodos `virtual` deben tener cuerpo

</details>

---

**Pregunta 15:** ¿Qué imprime?
```csharp
public interface ILogger
{
    void Log(string message);
}
public class ConsoleLogger : ILogger
{
    public void Log(string message) => Console.WriteLine(message);
}

ILogger logger = new ConsoleLogger();
logger.Log("Hello");
```
a) Hello  
b) Error: no se puede asignar clase a interface  
c) null  
d) ConsoleLogger

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) Hello**

Una clase que implementa una interface puede ser asignada a una variable de ese tipo de interface. Se llama `Log("Hello")` que imprime "Hello".

</details>

---

## 📚 MÓDULO 3: LINQ y Expresiones Lambda

### Conceptos Clave
- Lambda: `x => x * 2`
- `.Where()`, `.Select()`, `.FirstOrDefault()`, `.Any()`, `.All()`
- `.OrderBy()`, `.OrderByDescending()`
- `.Sum()`, `.Count()`, `.Max()`, `.Min()`

---

**Pregunta 16:** ¿Qué imprime?
```csharp
var numbers = new[] { 1, 2, 3, 4, 5 };
var result = numbers.Where(x => x > 2).Count();
Console.WriteLine(result);
```
a) 2  
b) 3  
c) 5  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) 3**

`.Where(x => x > 2)` filtra `{3, 4, 5}` (3 elementos), y `.Count()` cuenta cuántos hay.

</details>

---

**Pregunta 17:** ¿Qué imprime?
```csharp
var names = new[] { "Ana", "Bob", "Charlie" };
var result = names.FirstOrDefault(n => n.StartsWith("D"));
Console.WriteLine(result ?? "Not found");
```
a) Ana  
b) null  
c) Not found  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) Not found**

No hay nombres que empiecen con "D", entonces `FirstOrDefault` retorna `null`. El operador `??` devuelve "Not found".

</details>

---

**Pregunta 18:** ¿Cuál es equivalente?
```csharp
var result = numbers.Where(x => x % 2 == 0).Select(x => x * 2);
```
a) `numbers.Select(x => x % 2 == 0 ? x * 2 : 0)`  
b) `from x in numbers where x % 2 == 0 select x * 2`  
c) `numbers.Where(x => x * 2)`  
d) Ninguna

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) from x in numbers where x % 2 == 0 select x * 2**

La sintaxis de query (LINQ query syntax) es equivalente a la sintaxis de métodos (method syntax).

</details>

---

**Pregunta 19:** ¿Qué imprime?
```csharp
var numbers = new[] { 1, 2, 3, 4 };
var result = numbers.Any(x => x > 5);
Console.WriteLine(result);
```
a) true  
b) false  
c) null  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) false**

`.Any()` verifica si algún elemento cumple la condición. Ningún número es mayor que 5, entonces retorna `false`.

</details>

---

## 📚 MÓDULO 4: Manejo de Excepciones

### Conceptos Clave
- `try-catch-finally`
- `throw` vs `throw ex`
- Tipos de excepciones: `ArgumentException`, `NullReferenceException`, `InvalidOperationException`
- Custom exceptions

---

**Pregunta 20:** ¿Qué imprime?
```csharp
try
{
    int x = 10 / 0;
}
catch (DivideByZeroException)
{
    Console.WriteLine("Error");
}
finally
{
    Console.WriteLine("Done");
}
```
a) Error  
b) Done  
c) Error\nDone  
d) Exception no manejada

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) Error\nDone**

- Se lanza `DivideByZeroException`
- El `catch` imprime "Error"
- El `finally` **siempre** se ejecuta e imprime "Done"

</details>

---

**Pregunta 21:** ¿Cuál es correcto?
```csharp
a) throw new Exception("Error");
b) throw "Error";
c) throw Exception;
d) Todos son válidos
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) throw new Exception("Error")**

- `throw` requiere una instancia de `Exception`
- b) No se puede lanzar un string
- c) `Exception` es un tipo, no una instancia

</details>

---

**Pregunta 22:** ¿Qué hace esto?
```csharp
public void Process(string input)
{
    if (input == null)
        throw new ArgumentNullException(nameof(input));
}
```
a) Valida que input no sea null  
b) Error de sintaxis  
c) Siempre lanza excepción  
d) No hace nada

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) Valida que input no sea null**

`nameof(input)` devuelve el string "input", usado para indicar qué parámetro causó la excepción. Es una práctica común de validación.

</details>

---

## 📚 MÓDULO 5: Async/Await

### Conceptos Clave
- `async Task`, `async Task<T>`
- `await`
- `Task.Run()`, `Task.WhenAll()`, `Task.WhenAny()`

---

**Pregunta 23:** ¿Qué firma es correcta?
```csharp
a) public async Task<string> GetDataAsync()
b) public async string GetDataAsync()
c) public Task<string> async GetDataAsync()
d) public async void GetDataAsync()
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) public async Task\<string\> GetDataAsync()**

- Un método `async` debe retornar `Task`, `Task<T>`, o `void` (solo para event handlers)
- `async` va antes del tipo de retorno
- d) es válida sintácticamente pero es mala práctica (excepto en event handlers)

</details>

---

**Pregunta 24:** ¿Qué es correcto?
```csharp
a) var result = await GetDataAsync();
b) var result = GetDataAsync().Result;
c) Ambas funcionan
d) Ninguna
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) Ambas funcionan**

- `await` es la forma correcta y no bloquea
- `.Result` funciona pero **bloquea el hilo** y puede causar deadlocks

</details>

---

**Pregunta 25:** ¿Cuándo usar `async void`?
```csharp
a) Siempre
b) Nunca
c) Solo en event handlers
d) Solo en métodos Main
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: c) Solo en event handlers**

`async void` no permite manejar excepciones correctamente ni esperar su finalización. Solo se usa en event handlers porque la firma lo requiere.

</details>

---

## 📚 MÓDULO 6: SQL y MySQL

### Conceptos Clave
- SELECT, INSERT, UPDATE, DELETE
- WHERE, JOIN, GROUP BY, ORDER BY
- Aggregate functions: COUNT, SUM, AVG, MAX, MIN
- INNER JOIN, LEFT JOIN

---

**Pregunta 26:** ¿Qué hace esta query?
```sql
SELECT COUNT(*) FROM Users WHERE Age > 18;
```
a) Cuenta usuarios mayores de 18  
b) Selecciona usuarios mayores de 18  
c) Elimina usuarios mayores de 18  
d) Error de sintaxis

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) Cuenta usuarios mayores de 18**

`COUNT(*)` cuenta el número de filas que cumplen la condición `Age > 18`.

</details>

---

**Pregunta 27:** ¿Cuál es correcto?
```sql
a) SELECT * FROM Users WHERE Name = 'John'
b) SELECT * FROM Users WHERE Name == 'John'
c) SELECT * FROM Users WHERE Name LIKE 'John'
d) a y c son correctos
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: d) a y c son correctos**

- SQL usa `=` para comparación (no `==`)
- `LIKE` también funciona para comparaciones exactas (aunque es más usado con wildcards)

</details>

---

**Pregunta 28:** ¿Qué hace INNER JOIN?
```sql
SELECT * FROM Orders 
INNER JOIN Users ON Orders.UserId = Users.Id;
```
a) Retorna todas las orders con su user  
b) Retorna solo orders que tienen user  
c) Retorna todos los users  
d) Error

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) Retorna solo orders que tienen user**

`INNER JOIN` solo retorna filas donde hay coincidencia en ambas tablas. Orders sin user o users sin orders no aparecen.

</details>

---

**Pregunta 29:** ¿Qué imprime?
```sql
SELECT FirstName || ' ' || LastName AS FullName FROM Users;
```
a) Concatena nombres  
b) Error en MySQL (usar CONCAT)  
c) Suma nombres  
d) Ninguna

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) Error en MySQL (usar CONCAT)**

`||` es operador de concatenación en PostgreSQL y Oracle, pero NO en MySQL. En MySQL se usa `CONCAT(FirstName, ' ', LastName)`.

</details>

---

**Pregunta 30:** ¿Cuál ordena descendente?
```sql
a) SELECT * FROM Users ORDER BY Age DESC
b) SELECT * FROM Users ORDER BY Age ASC
c) SELECT * FROM Users SORT BY Age DESC
d) SELECT * FROM Users ORDER Age DESC
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) SELECT * FROM Users ORDER BY Age DESC**

- `DESC` = descendente (mayor a menor)
- `ASC` = ascendente (menor a mayor, es el default)
- `SORT BY` no existe en SQL estándar
- d) falta el `BY`

</details>

---

## 📚 MÓDULO 7: API REST

### Conceptos Clave
- HTTP Methods: GET, POST, PUT, DELETE, PATCH
- Status codes: 200, 201, 400, 401, 404, 500
- [HttpGet], [HttpPost], [Route], [FromBody], [FromQuery]
- RESTful principles

---

**Pregunta 31:** ¿Qué método HTTP para crear?
```csharp
a) GET
b) POST
c) PUT
d) DELETE
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) POST**

| Método | Uso |
|--------|-----|
| GET | Leer/obtener |
| POST | Crear |
| PUT | Actualizar completo |
| PATCH | Actualizar parcial |
| DELETE | Eliminar |

</details>

---

**Pregunta 32:** ¿Qué código de status para "creado exitosamente"?
```csharp
a) 200 OK
b) 201 Created
c) 204 No Content
d) 400 Bad Request
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: b) 201 Created**

| Código | Significado |
|--------|-------------|
| 200 | OK (éxito general) |
| 201 | Recurso creado |
| 204 | Éxito sin contenido |
| 400 | Error del cliente |
| 404 | No encontrado |
| 500 | Error del servidor |

</details>

---

**Pregunta 33:** ¿Qué es correcto?
```csharp
[HttpGet("users/{id}")]
public IActionResult GetUser(int id)
{
    var user = _service.GetUser(id);
    if (user == null)
        return NotFound();
    return Ok(user);
}
```
a) Sintaxis correcta  
b) Falta [Route]  
c) Debería ser [HttpPost]  
d) Error en return

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) Sintaxis correcta**

El atributo `[HttpGet("users/{id}")]` define tanto el método HTTP como la ruta. `Ok()` y `NotFound()` son métodos válidos de `ControllerBase`.

</details>

---

**Pregunta 34:** ¿Diferencia entre PUT y PATCH?
```csharp
a) PUT actualiza completo, PATCH parcial
b) PUT es para crear, PATCH para actualizar
c) No hay diferencia
d) PATCH no existe
```

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) PUT actualiza completo, PATCH parcial**

- **PUT**: Reemplaza todo el recurso
- **PATCH**: Modifica solo los campos enviados

</details>

---

**Pregunta 35:** ¿Qué hace [FromBody]?
```csharp
[HttpPost]
public IActionResult Create([FromBody] User user)
{
    // ...
}
```
a) Lee datos del body del request  
b) Lee datos de la query string  
c) Lee datos de la URL  
d) Error de sintaxis

<details>
<summary>✅ Ver respuesta</summary>

**Respuesta: a) Lee datos del body del request**

| Atributo | Fuente |
|----------|--------|
| `[FromBody]` | Body del request (JSON/XML) |
| `[FromQuery]` | Query string (?param=value) |
| `[FromRoute]` | URL ({id}) |
| `[FromHeader]` | Headers HTTP |

</details>

---

## 📚 MÓDULO 8: Código Desordenado - Arregla el Bug

### Ejercicio 1: Arregla este código
```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a - b;
    }
    
    public int Divide(int a, int b)
    {
        return a / b;
    }
    
    public bool IsEven(int number)
    {
        return number % 2 == 1;
    }
}
```

<details>
<summary>✅ Ver respuesta</summary>

**Bugs encontrados:**
1. `Add` hace resta en lugar de suma
2. `Divide` no valida división por cero
3. `IsEven` retorna `true` para impares

**Código corregido:**
```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }
    
    public int Divide(int a, int b)
    {
        if (b == 0)
            throw new DivideByZeroException();
        return a / b;
    }
    
    public bool IsEven(int number)
    {
        return number % 2 == 0;
    }
}
```

</details>

---

### Ejercicio 2: Arregla este código
```csharp
public class UserService
{
    private List<User> users;
    
    public User GetUser(int id)
    {
        return users.FirstOrDefault(u => u.Id = id);
    }
    
    public void AddUser(User user)
    {
        if (user.Name == null)
            throw new Exception("Invalid user");
        users.Add(user);
    }
}
```

<details>
<summary>✅ Ver respuesta</summary>

**Bugs encontrados:**
1. `users` no está inicializada (NullReferenceException)
2. `u.Id = id` es asignación, debería ser comparación `==`
3. Debería lanzar `ArgumentNullException` en vez de `Exception`

**Código corregido:**
```csharp
public class UserService
{
    private List<User> users = new List<User>();
    
    public User GetUser(int id)
    {
        return users.FirstOrDefault(u => u.Id == id);
    }
    
    public void AddUser(User user)
    {
        if (user.Name == null)
            throw new ArgumentNullException(nameof(user.Name));
        users.Add(user);
    }
}
```

</details>

---

### Ejercicio 3: Arregla este código
```csharp
public async Task<string> GetDataAsync()
{
    var result = await FetchFromApiAsync();
    return result.ToUpper();
}

public string ProcessData()
{
    var data = GetDataAsync();
    return data;
}
```

<details>
<summary>✅ Ver respuesta</summary>

**Bugs encontrados:**
1. `ProcessData` no es async pero llama método async
2. Falta `await` en `GetDataAsync()`
3. `data` es un `Task<string>`, no `string`

**Código corregido:**
```csharp
public async Task<string> GetDataAsync()
{
    var result = await FetchFromApiAsync();
    return result.ToUpper();
}

public async Task<string> ProcessDataAsync()
{
    var data = await GetDataAsync();
    return data;
}
```

</details>

---

### Ejercicio 4: SQL - Arregla esta query
```sql
SELECT * FROM Orders
WHERE UserId = NULL
ORDER BY CreatedAt
```

<details>
<summary>✅ Ver respuesta</summary>

**Bug encontrado:**
- `= NULL` debería ser `IS NULL`

**Query corregida:**
```sql
SELECT * FROM Orders
WHERE UserId IS NULL
ORDER BY CreatedAt
```

**Nota:** En SQL, `NULL` no es un valor, es la ausencia de valor. Por eso se usa `IS NULL` o `IS NOT NULL` en lugar de `=` o `!=`.

</details>

---

### Ejercicio 5: API - Arregla este controller
```csharp
[ApiController]
public class UsersController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        var users = _service.GetAllUsers();
        return users;
    }
    
    [HttpPost]
    public IActionResult Create(User user)
    {
        _service.Create(user);
        return Ok();
    }
}
```

<details>
<summary>✅ Ver respuesta</summary>

**Bugs encontrados:**
1. Falta `[Route("api/[controller]")]`
2. `return users` debería ser `return Ok(users)`
3. POST debería retornar `CreatedAtAction` o status 201

**Código corregido:**
```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        var users = _service.GetAllUsers();
        return Ok(users);
    }
    
    [HttpPost]
    public IActionResult Create([FromBody] User user)
    {
        var created = _service.Create(user);
        return CreatedAtAction(nameof(GetAll), created);
    }
}
```

</details>

---

## 💡 Tips para el Examen

| Tip | Descripción |
|-----|-------------|
| 📖 | **Lee TODA la pregunta** antes de responder |
| ❌ | **Elimina opciones obvias** primero |
| ⚠️ | **Cuidado con**: `=` vs `==`, `&&` vs `||`, `null` vs `""` |
| 🔄 | **LINQ es lazy**: no se ejecuta hasta enumerar |
| 🗄️ | **SQL**: `=` para comparar, `IS NULL` para null |
| 🌐 | **API**: GET=leer, POST=crear, PUT=update completo, DELETE=eliminar |
| ⏳ | **Async**: Siempre `await` en métodos `async`, usar `Task<T>` no `void` |

---

## 📊 Resumen Rápido

### Operadores C#
| Operador | Nombre | Ejemplo |
|----------|--------|---------|
| `??` | Null-coalescing | `x ?? "default"` |
| `?.` | Null-conditional | `obj?.Property` |
| `??=` | Null-coalescing assignment | `x ??= "default"` |
| `^` | Index from end | `arr[^1]` |
| `..` | Range | `arr[1..3]` |

### HTTP Status Codes
| Código | Significado |
|--------|-------------|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |

### LINQ Métodos Comunes
| Método | Uso |
|--------|-----|
| `.Where()` | Filtrar |
| `.Select()` | Transformar |
| `.FirstOrDefault()` | Primer elemento o default |
| `.Any()` | ¿Alguno cumple? |
| `.All()` | ¿Todos cumplen? |
| `.Count()` | Contar |
| `.OrderBy()` | Ordenar ASC |
| `.OrderByDescending()` | Ordenar DESC |

---

¡Buena suerte en tu examen! 🚀
