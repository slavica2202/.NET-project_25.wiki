# Common Mistakes in C#

## ❗ Frequent Errors and How to Avoid Them

### 🔸 Forgetting to Initialize Variables
```csharp
// ❌ Bad
int count;
Console.WriteLine(count); // Error: Use of unassigned variable

// ✅ Good
int count = 0;
Console.WriteLine(count);

### 🔸 Misusing null Values 

// ❌ Bad
string name = null;
Console.WriteLine(name.Length); // Throws NullReferenceException

// ✅ Good
string name = null;
if (name != null)
{
    Console.WriteLine(name.Length);
}

### 🔸  Not Using async/await Correctly

// ❌ Bad
public Task<int> GetData()
{
    return Task.Run(() => 5);
}

// ✅ Good
public async Task<int> GetData()
{
    return await Task.FromResult(5);
}

### 🔸  Not Validating User Input 

// ❌ Bad
int age = int.Parse(Console.ReadLine());

// ✅ Good
if (int.TryParse(Console.ReadLine(), out int age))
{
    Console.WriteLine($"You are {age} years old.");
}
else
{
    Console.WriteLine("Invalid input.");
}

### 🔸  Poor Naming and Code Structure 

// ❌ Bad
void D() { /* does something important */ }

// ✅ Good
void DeleteUserAccount() { /* clearly describes the action */ }
 
