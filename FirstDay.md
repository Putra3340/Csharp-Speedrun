# C#
## 1. Basic Structure
- Setup Console Project
- How to Run Hello World
- Full Structure
```
using System;
namespace MyFirstApp
{
    class Program
    {
        // Entry point
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

- Main Class Explain
- Datatype (int,float,double,char,string)
```
int age = 20;
float height = 170.5f;
double weight = 65.8;
char grade = 'A';       // single quote → single character
string name = "Putra";  // double quote → text
```

- Diff Char / String (‘ / “)
- Code in Main Function WriteLine and Write
```
Console.WriteLine("Name: " + name);
Console.Write("Age: ");
Console.WriteLine(age);
```
- Function Explanation with return type
```
private static void Test()
{
    // This is a comment
    /*
     This is a multi-line comment
     */
    string text = "This is a string with a newline character.\nSee?";
    string verbatim = @"This is a verbatim string literal.nSee?";
}
```
- String Explanation
```
string line1 = "Hello\nWorld";   // newline
string line2 = "She said: \"Hi!\""; // escape quote

Console.WriteLine(line1);
Console.WriteLine(line2);
```

- Create New Console Write Syntax (Local Function & Static Class abs)
```
namespace Tambahan
{
    public static class Konsol
    {
        public static void Tulis(string message)
        {
            System.Console.WriteLine($"{message}");
        }
    }
}
```
- Create New Console Writeline using escape char
```
namespace Tambahan
{
    public static class Konsol
    {
        public static void TulisNext(string message)
        {
            System.Console.Write($"{message}\n");
        }
    }
}
```
- Introduce Namespace Addressing (duplicate class)
```
namespace Tambahan
{
    public static class Console
    {
        public static void WriteLine(string message)
        {
            System.Console.WriteLine($"{message}");
        }
    }
}
```

- Class Human (name,age,address) Static
- Class multiple human new()
- Constructor introduction make class dynamic
- Global Variable
- Modifier (private,public) (protected,internal)
```
public class Siswa
{
    public string Name { get; set; }
    public int Age { get; set; }
    public void Introduce()
    {
        Console.WriteLine($"Hello, my name is {Name} and I am {Age} years old.");
    }
    public Siswa(string nama = "gaada nama",int umur = 0)
    {
        Name = nama;
        Age = umur;
    }
}
```
- Multiple Files
- Array ? List
- TASK CRUD LIST

