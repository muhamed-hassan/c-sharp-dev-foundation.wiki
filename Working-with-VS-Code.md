# [VS Code IDE](https://en.wikipedia.org/wiki/Visual_Studio_Code):

## Install .Net SDK

[Download link](https://aka.ms/vscDocs/dotnet/download)

***

## Add `C# Extension` to VS-Code IDE:

**`File > Preferences > Extensions`**

![image](https://user-images.githubusercontent.com/17825804/233657597-c9f1e169-3073-415b-8468-e557d2595b9b.png)

***

## Working a C# starter project: 

### Option 1:

From command line: `dotnet new console -o C-sharp_Foundation` 

![create c# console project](https://user-images.githubusercontent.com/17825804/233658714-488500ef-7c9a-4411-8ecf-82b430dcb3e8.png)

If you gone through this option, then you have to replace the generated code inside `Program.cs` by the below one:

```
namespace com.practice
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");
        }
    }
}
```

### Option 2:

* Re-use the existing starter project by downloading it as a zip-file as below 

![image](https://user-images.githubusercontent.com/17825804/233656419-9bcbd978-4c8f-4f04-ba58-0cef46c651b0.png)

***

## Open created project: 

**`File > Open Folder`**

***

## Run C# starter project to check the output of the written code:

From command line: `dotnet run`

![Hello World](https://user-images.githubusercontent.com/17825804/233659070-667975de-6147-4950-9bfe-00ec84c2481d.png)


