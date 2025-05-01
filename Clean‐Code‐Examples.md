# Clean Code Examples

❌ Bad:
```csharp
int x = 10;
int y = 20;
int z = x + y;
Console.WriteLine(z);

✅ Good:
int length = 10;
int width = 20;
int area = length + width;
Console.WriteLine(area);


---

#### 5. ⚠️ **Common Mistakes**

Page name: `Common-Mistakes`

Example content:
```markdown
# Common Mistakes in C#

- Forgetting to initialize variables
- Misusing null values
- Not using async/await correctly
- Not validating user input
- Poor naming

🛡️ Always test your code and use meaningful names!