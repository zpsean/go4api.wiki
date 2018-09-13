## User Guide  

### Contents  
- [Getting Started](#getting-started)
- [Tutorials](#tutorials)

**Basic Test Case Json Syntax**
```js
[
  {
    "TestCase-Syntax-001": {
      "priority": "1",
      "parentTestCase": "root",
      "inputs": ["s1ParentTestCase_out.csv", "join", "s1ParentTestCase_out2.csv"],
      "request": {
        "method": "GET|POST|PUT|DELETE",
        "path": "https://api.douban.com/v2/movie/top250",
        "headers": {
          "User-Agent": ""
        },
        "queryString": {
          "pageIndex": "1",
          "pageSize": "12"
        },
        "payload": {
          "text": {
            "id": "1000000001",
            "Name": "Name",
            "province": "province",
            "city": "city"
          },
          "filename": "uploadfile.xlsx",
          "name": "excel"
        }
      },
      "response": {
        "status": {
          "Equals": 200
        },
        "headers": {
          "Content-Type": {
            "Contains": "application/json"
          }
        },
        "body": {
          "$.start": {
            "GreaterOrEquals": 0
          }
        }
      },
      "outputs": [
        {
          "filename": "s2ParentTestCase_out.csv",
          "format": "csv",
          "data": {
            "title": ["$.subjects.0.title"],
            "count2": [20]
          }
        }
      ]
    }
  }
]
```
### 1. Getting Started  

### 2. Tutorials  

### 3. Test Case Json Layout and Keywords   
  
**3.1 Layout:**  
- Each Json file is an Array of Test Cases  
- Each Test Case is also Json
- Each Test Case Json has the Test Case Name as the key, make sure it is distinct  
  
**3.2 Keywords:** 
- priority `(required)`  
- parentTestCase  
- inputs  
- request  
  - method `(GET|POST|PUT|DELETE)`  
  - path  
  - headers  
  - queryString  
  - payload `(required for PSOT/PUT body)`  
- response  
  - status `(200, 201, etc.)`  
  - headers  
  - body `(response body)` 
- outputs  
  
### 4. Results lookup path in `response body`  
**4.1 `response` structure**  
In Go4Api, the `response` has the structure with assertion key, expected results, actual results
```js
- response  
  - status
    - <assertion key> <expected results>
  - headers  
    - <header key> <assertion key> <expected results>
  - body  
    - <body lookup path> <assertion key> <expected results>
```

**4.2 Go4Api supports the actual results search in `response body` using lookup path, the syntax like**  
```js
"$.start"
"$.subjects.#"
"$.total"
"$.subjects.0.title"
```

### 5. Inputs
### 6. Outputs
### 7. Assertion Key in `response` and `outputs`
There supports the assertion keys:
- Equals `(for all types)` 
- NotEquals `(for all types)`        
- Contains `(for String)`      
- StartsWith `(for String)`        
- EndsWith `(for String)`          
- Less `(for String)`              
- LessOrEquals `(for String)`      
- Greater `(for Numbers)`           
- GreaterOrEquals `(for Numbers)`   
- In `(check if item is in Array/Slice)`               
- NotIn `(check if item is not in Array/Slice)`            
- Has `(check if Array/Slice has item)`              
- NotHas `(check if Array/Slice does not has item)`            
- Match`(uses regular expression to assert String)`             

**Assertion**  
  
Fuzz Rules  
Mutation Rules  


