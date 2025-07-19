# Naming Conventions

---

## 1. General Naming :

- Use meaningful and concise names.
- Avoid generic, vague, or overly long names.
- If using CamelCase, capitalize all letters of the abbreviation (e.g. `HTTPServer`, `XMLParser`)

---

## 2. Packages and Modules :

- Use lowercase.
- Use underscores to separate multiple words.

---

## 2. Classes :

- Use PascalCase (Each Word Starts with a Capital).
- If it's a model, end the class name with `Model`.
- If it's a form, end the class name with `Form` (use camelCase).
- **Class attribute**:  
  - Prefix with `m_` (for model fields)  
  - Prefix with `f_` (for form fields)

---

## 3. Variables :

- Use snake_case (lowercase words separated by underscores).
- Use a single underscore `_` at the beginning for non-public (internal) variables.

---

## 5. Methods :

- Use lowercase or snake_case.
- Prefix non-public methods with `_`.

---

## 6. Method Arguments :

- Always use `self` as the first argument in instance methods.

---

## 7. Functions :

- Use lowercase or snake_case for function names.

---

## 7. Constants :

- Use uppercase letters for constants.
- Use underscore to separate multiple words.

---

## 9. Specific Names Rules :

Follow specific naming patterns to improve clarity and consistency:

- **Boolean Variables or Methods**: Start names with `is`, `has`, or `can`
- **Collections**: Use plural names for lists or sets
- **Count Variables**: Start names with `n` to show it's a number or count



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

<strong>Right: </strong>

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





