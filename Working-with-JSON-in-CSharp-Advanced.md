## 🎯 **Working with JSON in C# (Advanced)**

C# provides a rich set of libraries and tools to handle JSON data efficiently. Whether you're dealing with APIs, web services, or configuration files, mastering advanced JSON manipulation techniques in C# can help you work with data in complex and optimized ways. This tutorial will dive into advanced methods for parsing, serializing, and working with JSON data in C# using the `Newtonsoft.Json` library and built-in .NET features.

---

### **1. Introduction to JSON in C#**

JSON (JavaScript Object Notation) is a lightweight, human-readable format for data interchange. In C#, we often work with JSON using libraries like `Newtonsoft.Json` (also known as Json.NET) and the built-in `System.Text.Json` library.

This advanced tutorial will cover:
- Parsing and serializing complex JSON structures.
- Working with large JSON files.
- Custom JSON converters and deserializers.
- Error handling and validation.
- Using JSON with web APIs and services.
- Advanced techniques for performance optimization.

---

### **2. Setting Up C# for JSON**

For working with JSON in C#, the most common libraries are `Newtonsoft.Json` and `System.Text.Json`.

#### **2.1 Installing Newtonsoft.Json (Json.NET)**

If you're using `Newtonsoft.Json`, you'll need to install it via NuGet. Run the following command in your NuGet Package Manager Console:

```bash
Install-Package Newtonsoft.Json
```

#### **2.2 Using System.Text.Json (Built-in Library)**

`System.Text.Json` is included in .NET Core 3.0 and later, so you don't need to install anything. However, if you're using an older version of .NET, you can install it via NuGet:

```bash
Install-Package System.Text.Json
```

---

### **3. Advanced JSON Parsing and Serialization**

#### **3.1 Parsing Complex JSON Structures**

In C#, JSON data is typically parsed into objects or dictionaries. Advanced parsing involves dealing with deeply nested JSON objects, arrays, and handling dynamic types.

**Example: Complex JSON Structure**

```json
{
  "user": {
    "id": 123,
    "name": "John Doe",
    "address": {
      "street": "123 Main St",
      "city": "Anytown"
    },
    "orders": [
      {
        "orderId": "001",
        "amount": 100.0
      },
      {
        "orderId": "002",
        "amount": 200.0
      }
    ]
  }
}
```

**C# Code to Parse This JSON:**

```csharp
using Newtonsoft.Json;
using System;

public class Program
{
    public class Order
    {
        public string OrderId { get; set; }
        public double Amount { get; set; }
    }

    public class Address
    {
        public string Street { get; set; }
        public string City { get; set; }
    }

    public class User
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public Address Address { get; set; }
        public Order[] Orders { get; set; }
    }

    public static void Main(string[] args)
    {
        string json = @"
        {
            ""user"": {
                ""id"": 123,
                ""name"": ""John Doe"",
                ""address"": {
                    ""street"": ""123 Main St"",
                    ""city"": ""Anytown""
                },
                ""orders"": [
                    { ""orderId"": ""001"", ""amount"": 100.0 },
                    { ""orderId"": ""002"", ""amount"": 200.0 }
                ]
            }
        }";

        // Parse the JSON into an object
        var user = JsonConvert.DeserializeObject<dynamic>(json);

        // Accessing nested data
        Console.WriteLine($"User: {user.user.name}");
        Console.WriteLine($"City: {user.user.address.city}");
        Console.WriteLine($"First Order Amount: {user.user.orders[0].amount}");
    }
}
```

**Output:**
```
User: John Doe
City: Anytown
First Order Amount: 100.0
```

---

#### **3.2 Serializing Complex Objects**

When dealing with complex objects, you can serialize them to JSON for easy storage or transmission. You may need custom converters if you’re dealing with non-standard types.

**Custom Converter for DateTime:**

```csharp
using Newtonsoft.Json;
using System;

public class Program
{
    public class Event
    {
        public string Name { get; set; }
        public DateTime Date { get; set; }
    }

    public static void Main(string[] args)
    {
        var eventObj = new Event { Name = "Conference", Date = DateTime.Now };

        // Serialize with custom format for DateTime
        string json = JsonConvert.SerializeObject(eventObj, new JsonSerializerSettings
        {
            DateFormatString = "yyyy-MM-dd"
        });

        Console.WriteLine(json);
    }
}
```

**Output:**
```json
{"Name":"Conference","Date":"2023-03-16"}
```

---

### **4. Working with Large JSON Files**

When dealing with large JSON files, it's essential to avoid loading the entire file into memory at once. Using `JsonReader` and `JsonWriter`, you can process JSON in a streaming fashion.

#### **4.1 Streaming Large JSON Files**

```csharp
using Newtonsoft.Json;
using System;
using System.IO;

public class Program
{
    public static void Main(string[] args)
    {
        string path = "largefile.json";

        using (StreamReader sr = new StreamReader(path))
        using (JsonReader reader = new JsonTextReader(sr))
        {
            while (reader.Read())
            {
                if (reader.TokenType == JsonToken.StartObject)
                {
                    // Read a new object
                    dynamic obj = JsonConvert.DeserializeObject(reader.ReadAsString());
                    Console.WriteLine(obj.name); // Access fields dynamically
                }
            }
        }
    }
}
```

This approach minimizes memory usage by processing one part of the file at a time.

---

### **5. Custom JSON Converters and Deserializers**

#### **5.1 Custom Converters**

In some cases, you need to create custom converters to handle non-standard types or specific data transformation during deserialization.

**Example: Converting a Unix Timestamp to DateTime**

```csharp
using Newtonsoft.Json;
using System;

public class UnixTimestampConverter : JsonConverter
{
    public override bool CanConvert(Type objectType)
    {
        return objectType == typeof(DateTime);
    }

    public override object ReadJson(JsonReader reader, Type objectType, object existingValue, JsonSerializer serializer)
    {
        long timestamp = (long)reader.Value;
        return DateTimeOffset.FromUnixTimeSeconds(timestamp).DateTime;
    }

    public override void WriteJson(JsonWriter writer, object value, JsonSerializer serializer)
    {
        writer.WriteValue(((DateTime)value).ToUniversalTime().Subtract(new DateTime(1970, 1, 1))).TotalSeconds);
    }
}

public class Program
{
    public class Event
    {
        [JsonConverter(typeof(UnixTimestampConverter))]
        public DateTime StartTime { get; set; }
    }

    public static void Main(string[] args)
    {
        string json = "{\"StartTime\": 1616166160}";

        Event e = JsonConvert.DeserializeObject<Event>(json);
        Console.WriteLine($"Event Start Time: {e.StartTime}");
    }
}
```

**Output:**
```
Event Start Time: 2021-03-20 12:29:20
```

---

### **6. Using JSON in APIs and Web Services**

JSON is the primary format for data exchange in modern web APIs. In C#, you can easily interact with web services using libraries like `HttpClient`.

#### **6.1 Sending JSON Data in HTTP Requests**

```csharp
using System;
using System.Net.Http;
using System.Text;
using Newtonsoft.Json;

public class Program
{
    public static async Task Main(string[] args)
    {
        var client = new HttpClient();
        var apiUrl = "https://jsonplaceholder.typicode.com/posts";

        var newPost = new
        {
            title = "foo",
            body = "bar",
            userId = 1
        };

        string jsonData = JsonConvert.SerializeObject(newPost);
        var content = new StringContent(jsonData, Encoding.UTF8, "application/json");

        var response = await client.PostAsync(apiUrl, content);
        var responseString = await response.Content.ReadAsStringAsync();

        Console.WriteLine(responseString);
    }
}
```

**Output:**
```json
{
  "title": "foo",
  "body": "bar",
  "userId": 1,
  "id": 101
}
```

---

### **7. JSON Error Handling and Validation**

Handling errors gracefully is crucial when dealing with JSON data. Invalid JSON or mismatched structures can cause exceptions that need to be handled.

#### **7.1 JSON Validation with Custom Error Handling**

```csharp
using Newtonsoft.Json;
using System;

public class Program
{
    public static void Main(string[] args)
    {
        string invalidJson = "{\"name\": \"John\", \"age\": }"; // Malformed JSON

        try
        {
            var obj = JsonConvert.DeserializeObject(invalidJson);
        }
        catch (JsonException ex)
        {
            Console.WriteLine($"JSON Parsing Error: {ex.Message}");
        }
    }
}
```

**Output:**
```
JSON Parsing Error: Unexpected character encountered while parsing value: }. Path '', line 1, position 24.
```

---

### **8. Conclusion**

In this advanced guide to working with JSON in C#, we've covered:
- Parsing and serializing complex and nested JSON structures.
- Streaming and handling large JSON files efficiently.
- Creating custom JSON converters for non-standard data.
- Using JSON in web API requests and responses.
- Error handling and validation techniques for robust applications.

Mastering these advanced JSON techniques in C# will help you work efficiently with real-world data and APIs, improving both performance and scalability of your applications.