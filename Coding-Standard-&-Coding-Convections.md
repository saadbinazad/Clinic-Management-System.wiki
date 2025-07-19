<h1 align="center"><u><strong>Naming Convention </strong></u></h1>

---

## 1. General Naming :

- Use meaningful and concise names.
- Avoid generic, vague, or overly long names.
```python
# Bad
data_structure = []
my_list = []
dictionary_for_the_purpose_of_storing_data = {}

# Good
user_profile = {"name": "Alice", "age": 25}
menu_options = ["Home", "About", "Contact"]
word_definitions = {"Python": "A programming language"}
```
- If using CamelCase, capitalize all letters of the abbreviation (e.g. `HTTPServer`, `XMLParser`)

---

## 2. Packages and Modules :

- Use lowercase.
- Use underscores to separate multiple words.
```python
# Correct
import data_cleaner
import report_generator
```
---

## 2. Classes :

- Use PascalCase (Each Word Starts with a Capital).
- If it's a model, end the class name with `Model`.
- If it's a form, end the class name with `Form` (use camelCase).
- **Class attribute**:  
  - Prefix with `m_` (for model fields)  
  - Prefix with `f_` (for form fields)
```python
#correct
class UserModel:
    def __init__(self, user_id):
        self.m_userId = user_id

class loginForm:
    def __init__(self, email):
        self.f_email = email
```
---

## 3. Variables :

- Use snake_case (lowercase words separated by underscores).
- Use a single underscore `_` at the beginning for non-public (internal) variables.
```python
# Correct
student_id = 123
exam_score = 90
_temp_value = 5  # internal use only

```
---

## 5. Methods :

- Use lowercase or snake_case.
- Prefix non-public methods with `_`.
```python
# Good
def calculate_total():
    pass

def _fetch_internal_data():
    pass
```
---

## 6. Method Arguments :

- Always use `self` as the first argument in instance methods.
```python
class Student:
    def set_name(self, name):
        self.name = name
```
---

## 7. Functions :

- Use lowercase or snake_case for function names.
```python
def calculate_total():
    pass

def login_user():
    pass
```
---

## 7. Constants :

- Use uppercase letters for constants.
- Use underscore to separate multiple words.
```python
# Correct
MAX_USERS = 100
DEFAULT_TIMEOUT = 30
```
---

## 9. Specific Names Rules :

Follow specific naming patterns to improve clarity and consistency:

- **Boolean Variables or Methods**: Start names with `is`, `has`, or `can`
```python
is_logged_in = True
has_permission = False
can_submit = True
```
- **Collections**: Use plural names for lists or sets
```python
users = ["admin", "editor", "viewer"]
orders = [101, 102, 103]
```
- **Count Variables**: Start names with `n` to show it's a number or count
```python
n_users = len(users)
n_orders = 3
```
<h1 align="center"><u><strong>Code Layout</strong></u></h1>


<h1><u><strong>1. Indentation </strong></u></h1>

• Python uses indentation to define code blocks. 

• Use 4 spaces per indentation level

<strong>Right:</strong> 

<img width="481" height="177" alt="image" src="https://github.com/user-attachments/assets/0d3c1804-e809-42ab-a4f2-8ca5ac9fbc8b" />

 
<strong>Wrong: </strong>

<img width="491" height="169" alt="image" src="https://github.com/user-attachments/assets/f97512b5-8060-4690-868e-78d43aad4e16" />


<h1><u><strong> 2. Imports</strong></u></h1>

• Put imports at the top of the file.  

• Group in 3 sections: standard libs, third-party libs, local modules. 

• One import per line. 

<strong>Right: </strong>> 

<img width="648" height="330" alt="image" src="https://github.com/user-attachments/assets/9902790d-ba1f-41b1-9368-c461d9f39d84" />

<strong>Wrong: </strong>

<img width="698" height="177" alt="image" src="https://github.com/user-attachments/assets/c102b168-ebfc-4bcc-91a5-ad64be350381" />

<h1><u><strong> 3. Blank Lines </strong></u></h1>

•2 blank lines between top-level functions and classes.

•1 blank line between methods inside a class.

<img width="525" height="175" alt="image" src="https://github.com/user-attachments/assets/2ee1af8e-1ff9-46a6-8755-3392f6e705f9" />


<h1><u><strong>4. Line Length  </strong></u></h1>

•Keep lines ≤ 79 characters.

•Use \ or parentheses for long expressions.

<strong>Right:</strong> 

<img width="809" height="298" alt="image" src="https://github.com/user-attachments/assets/ec19ea01-9485-43b9-bfd0-7e45990ea5e7" />


<strong>Wrong: </strong>

<img width="975" height="168" alt="image" src="https://github.com/user-attachments/assets/d1658aac-93d4-4c15-9ad4-08818a1f71fe" />

<h1><u><strong> 5. Spaces in Expressions  </strong></u></h1>

<strong>Right:</strong> 

<img width="273" height="89" alt="image" src="https://github.com/user-attachments/assets/8dcc41be-ed0d-4873-9893-fda937956c4f" />

<strong>Wrong: </strong>

<img width="300" height="92" alt="image" src="https://github.com/user-attachments/assets/b5c30aaa-4f40-46c6-863b-276c0085ceb3" />


<h1><u><strong> 6. Function and Variable Naming </strong></u></h1>

•Use snake_case for functions and variables.

•Use CamelCase for class names.

<img width="423" height="156" alt="image" src="https://github.com/user-attachments/assets/b9499dd7-e9b2-43f7-b5bb-ba2e430604a3" />

<h1><u><strong>7. Main Block Layout</strong></u></h1>

•Use this to prevent code from running on import.

<img width="442" height="172" alt="image" src="https://github.com/user-attachments/assets/cce675fd-6537-455f-9878-bf1236fe25b6" />

<h1><u><strong>8. Correct Way to Write a Multi-line Dictionary </strong></u></h1>

<strong>Right:</strong> 

<img width="645" height="281" alt="image" src="https://github.com/user-attachments/assets/df96e54d-1eb7-4032-9af6-d09571b2caa6" />

<strong>Wrong: </strong>

<img width="642" height="194" alt="image" src="https://github.com/user-attachments/assets/97e77c9b-baca-4f94-ad55-7da430772533" />




<h1 align="center"><u><strong>Coding Standard</strong></u></h1>

<h1><u><strong>1.Consistency</strong></u></h1>

● Maintain a uniform structure in file organization, indentation, spacing, and
naming.

● Follow a consistent approach across all modules like patient records, billing,
appointments, etc.

<strong>Example:</strong>

<img width="460" height="101" alt="Screenshot 2025-07-19 192825" src="https://github.com/user-attachments/assets/3e45108a-4c65-4eb2-82f8-bfdb95b79805" />


<h1><u><strong>2.Naming Constant</strong></u></h1>

<h1><u><strong>2.1.Variables</strong></u></h1>

● Use snake_case for variable names.


● The name should clearly tell what it stores.

<strong>Good:</strong>


<img width="333" height="85" alt="Screenshot 2025-07-19 194013" src="https://github.com/user-attachments/assets/ae3bc1c4-af89-4a6c-907b-2ab341b43b57" />



<strong>Bad:</strong>



<img width="352" height="44" alt="Screenshot 2025-07-19 194118" src="https://github.com/user-attachments/assets/0de25d46-1729-402b-9b9e-171faffb60a1" />


<h1><u><strong>2.2.Constants</strong></u></h1>

● Constants use ALL_CAPS.

<strong>Example:</strong>



<img width="423" height="52" alt="Screenshot 2025-07-19 194352" src="https://github.com/user-attachments/assets/f6082dda-49b4-4db2-b465-cc24622e3386" />

<h1><u><strong>2.3.Functions</strong></u></h1>


● Use snake_case.


● The function name should sound like what it does.


<strong>Example:</strong>


<img width="352" height="110" alt="Screenshot 2025-07-19 194721" src="https://github.com/user-attachments/assets/0e16c501-348b-409a-8a0b-170008b1e135" />

<h1><u><strong>2.4.Classes</strong></u></h1>

● Use CamelCase.


● Class names should be nouns, like objects/entities in the hospital.

<strong>Example:</strong>

<img width="364" height="119" alt="Screenshot 2025-07-19 195026" src="https://github.com/user-attachments/assets/e29e3a93-7189-43c6-8cc3-4c0f14e52abe" />

<h1><u><strong>2.5.Modules and packages</strong></u></h1>

● Use lowercase names.


● Avoid underscores when possible.

<strong>Example:</strong>


<img width="283" height="43" alt="Screenshot 2025-07-19 203633" src="https://github.com/user-attachments/assets/d5999a77-2dc8-4302-9f2a-f122ea36996d" />

<h1><u><strong>3.Comments & Docstrings</strong></u></h1>


● Write docstrings for all functions and classes.


● Use comments to explain “why”, not just “what”.

<strong>Example:</strong>



<img width="598" height="274" alt="Screenshot 2025-07-19 195813" src="https://github.com/user-attachments/assets/b822ed8b-60be-40cc-ae36-23676c404059" />

<h1><u><strong>4.Identation & Formating</strong></u></h1>


● Use 4 spaces per indent (not tabs).


● Keep lines ≤ 79 characters.



<strong>Example:</strong>


<img width="502" height="80" alt="Screenshot 2025-07-19 200507" src="https://github.com/user-attachments/assets/14cec5c8-2ae8-484f-af50-60681c7050c0" />



<h1><u><strong>5.Error Handling</strong></u></h1>

● Always handle possible exceptions using try-except.


● Be specific with error types.


<strong>Example:</strong>

<img width="441" height="112" alt="Screenshot 2025-07-19 200611" src="https://github.com/user-attachments/assets/a1da2d50-2a5b-4941-bb5d-c1077c4994a9" />


<h1><u><strong>6.Import Structure</strong></u></h1>


● Group in this order:


 1. Standard libraries


 2. Third-party libraries


 3. Your own modules


<strong>Example:</strong>


<img width="488" height="166" alt="Screenshot 2025-07-19 200843" src="https://github.com/user-attachments/assets/199045c9-38fb-4cf5-a8f1-a4674ef944e7" />

<h1><u><strong>7.Security</strong></u></h1>

● Always sanitize user input to avoid injection attacks or crashes.


<strong>Example:</strong>

<img width="610" height="77" alt="Screenshot 2025-07-19 201006" src="https://github.com/user-attachments/assets/ece15724-7533-409c-ab18-89db8c363d06" />

<h1><u><strong>8.URL Naming(for web-based systems)</strong></u></h1>


● Use lowercase with hyphens.


<strong>Example:</strong>


<img width="363" height="37" alt="Screenshot 2025-07-19 202358" src="https://github.com/user-attachments/assets/de9156ed-241f-431c-b67f-4dbbcaba221e" />


<h1><u><strong>9.Code Readability</strong></u></h1>

● Break big tasks into smaller functions.


● Use meaningful names everywhere.


<strong>Example:</strong>


<img width="471" height="124" alt="Screenshot 2025-07-19 202514" src="https://github.com/user-attachments/assets/f50685a4-0acd-4530-a539-a3699e3671b7" />


<h1><u><strong>10.Reusability</strong></u></h1>

● Don’t repeat code — make reusable functions.


<strong>Example:</strong>

<img width="303" height="125" alt="Screenshot 2025-07-19 202634" src="https://github.com/user-attachments/assets/f3b1cae7-9a72-4fdb-9ff0-e6331ddd7935" />


<h1><u><strong>11.Testing</strong></u></h1>

● Write tests using unittest or pytest.

<strong>Example:</strong>


<img width="573" height="144" alt="Screenshot 2025-07-19 234327" src="https://github.com/user-attachments/assets/f8c502d7-ec54-4b4a-9c91-3830211a3d1a" />

