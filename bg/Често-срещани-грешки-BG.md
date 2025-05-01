# Често срещани грешки в C#

## ❗ Чести грешки и как да ги избегнем

### 🔸 Забравена инициализация на променливи

```csharp
// ❌ Лошо
int count;
Console.WriteLine(count); // Грешка: Използване на неинициализирана променлива

// ✅ Добре
int count = 0;
Console.WriteLine(count);
```
### 🔸 Неправилно използване на null стойности
``` csharp

// ❌ Лошо
string name = null;
Console.WriteLine(name.Length); // Извежда NullReferenceException

// ✅ Добре
string name = null;
if (name != null)
{
    Console.WriteLine(name.Length);
}
```

### 🔸 Неправилно използване на async/await
```csharp

// ❌ Лошо
public Task<int> GetData()
{
    return Task.Run(() => 5);
}

// ✅ Добре
public async Task<int> GetData()
{
    return await Task.FromResult(5);
}
```

### 🔸 Без валидация на входните данни
```csharp

// ❌ Лошо
int age = int.Parse(Console.ReadLine());

// ✅ Добре
if (int.TryParse(Console.ReadLine(), out int age))
{
    Console.WriteLine($"Ти си на {age} години.");
}
else
{
    Console.WriteLine("Невалиден вход.");
}
```

### 🔸 Лоши имена и структура на кода
```csharp

// ❌ Лошо
void D() { /* прави нещо важно */ }

// ✅ Добре
void DeleteUserAccount() { /* ясно описва действието */ }
```

## 🛡️ Съвети за избягване на грешки
Винаги инициализирайте променливите си.

Работете внимателно с null стойности.

Използвайте правилно async и await при асинхронен код.

Валидирайте всички входни данни.

Използвайте смислени и описателни имена.

Тествайте и преглеждайте кода си редовно.

