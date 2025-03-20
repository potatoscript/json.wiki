# **🎁 JSON Data Types: The Magic Toolbox!**

Imagine you have a **magic toolbox** that can store different kinds of items. Each item in the toolbox serves a special purpose. In the world of JSON, these items are called **data types**. 🧰✨

When you create a **JSON object** or **array**, you need to decide what kind of **values** to store. JSON gives you six types of values to choose from, each with its own unique characteristics.

---

## **🔑 The 6 Main JSON Data Types:**

1. **String** – For text and words 📝
2. **Number** – For numbers and math 🔢
3. **Boolean** – For true/false answers ✅❌
4. **Null** – For nothing or empty slots ⚫️
5. **Object** – For storing key-value pairs 🎩📚
6. **Array** – For storing lists 📋

Let’s explore them one by one! 🌟

---

## **📝 1. Strings: Words and Text**

A **string** is a piece of text, wrapped inside **double quotes** `"` or **single quotes** `'`. Strings can hold **letters**, **numbers**, **symbols**, and even **spaces**.

### **📚 Example: Basic Strings**
```json
{
  "name": "Lucy",
  "city": "Tokyo",
  "language": "Japanese"
}
```

### **Explanation:**
- `"name"`, `"city"`, and `"language"` are the **keys**.
- `"Lucy"`, `"Tokyo"`, and `"Japanese"` are **string values**.

---

### **🔡 Fun Fact:**
Strings in JSON can hold almost any text, but they must be enclosed in **double quotes**. Single quotes (`'`) are not allowed in JSON.

### **🚨 Invalid String Example**
```json
{
  'name': 'Lucy'  // ❌ Incorrect
}
```
✅ Use double quotes instead:
```json
{
  "name": "Lucy"
}
```

---

## **🔢 2. Numbers: All About Digits**

A **number** in JSON can be an **integer** (whole number) or a **decimal** (floating-point number). It’s used for anything involving **math** or **counting**. You don’t need quotes for numbers! 🎯

### **📊 Example: Basic Numbers**
```json
{
  "age": 25,
  "price": 99.99,
  "height": 170
}
```

### **Explanation:**
- `25` is an **integer**.
- `99.99` is a **decimal number**.
- `170` is another **integer**.

---

### **⚠️ Be Careful:**
Numbers can’t be written as strings. This is **invalid**:
```json
{
  "age": "25"  // ❌ Incorrect, this is a string!
}
```

✅ Correct:
```json
{
  "age": 25  // ✅ Correct, this is a number!
}
```

---

## **✅ 3. Boolean: True or False**

A **boolean** is like a **switch**. It can only be **true** or **false**. It’s useful when you want to store data that answers a **yes/no** or **on/off** type of question. 🔥❄️

### **🔎 Example: Boolean Values**
```json
{
  "isAdmin": true,
  "isLoggedIn": false,
  "hasDiscount": true
}
```

### **Explanation:**
- `true` means **yes** or **on**.
- `false` means **no** or **off**.

---

### **🤔 Fun Fact:**
Booleans are always written in **lowercase** (`true` and `false`). Writing them as **"True"** or **"False"** (with quotes) makes them strings, not booleans.

---

## **⚫️ 4. Null: The Empty Spot**

**Null** is like an **empty box**. It’s used when you want to say, “There’s nothing here.” It’s often used when the value is **unknown**, **missing**, or **not available**. 🕳️❌

### **🕰️ Example: Using Null**
```json
{
  "middleName": null,
  "phoneNumber": null
}
```

### **Explanation:**
- `null` means **no value**.
- It’s different from a **blank string** (`""`), which is an empty text.

---

### **⚠️ Warning:**
Don’t use quotes around `null`, or it becomes a **string**.
```json
{
  "middleName": "null"  // ❌ Incorrect!
}
```

✅ Correct:
```json
{
  "middleName": null
}
```

---

## **🎩 5. Objects: Key-Value Pairs**

A **JSON object** is a collection of **key-value pairs**. It’s like a **dictionary** where each key has a specific value. Objects are enclosed in **curly braces** `{ }`. 🕰️📚

### **📖 Example: JSON Object**
```json
{
  "title": "Harry Potter",
  "author": "J.K. Rowling",
  "year": 1997
}
```

### **Explanation:**
- `"title"`, `"author"`, and `"year"` are the **keys**.
- The values can be a **string**, **number**, or even another **object**.

---

## **📋 6. Arrays: Lists of Values**

An **array** is a list of **values** enclosed in **square brackets** `[ ]`. Arrays are used to store **multiple values** in a single variable. You can store **strings**, **numbers**, **booleans**, **null**, **objects**, and even **other arrays** in a JSON array. 🎯📋

### **📚 Example: JSON Array**
```json
{
  "books": [
    "Harry Potter",
    "The Hobbit",
    "Percy Jackson"
  ]
}
```

### **Explanation:**
- `books` is an **array** containing three **strings**.
- Arrays can store any type of value and keep them **ordered**.

---

## **⚡ JSON Data Types in Action!**

Let’s combine everything into one big example to see how JSON data types can work together. 🎉

---

### **🌟 Final Example: JSON with All Data Types**

```json
{
  "name": "Lucy",
  "age": 25,
  "isStudent": false,
  "hobbies": ["coding", "reading", "running"],
  "address": {
    "city": "Tokyo",
    "country": "Japan"
  },
  "graduationYear": null
}
```

### **Explanation:**
- `"name"` is a **string**.
- `"age"` is a **number**.
- `"isStudent"` is a **boolean**.
- `"hobbies"` is an **array** of strings.
- `"address"` is an **object** with two keys (`city` and `country`).
- `"graduationYear"` is **null**, meaning no value is set.

