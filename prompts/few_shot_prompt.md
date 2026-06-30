# Few-Shot Prompt

## Objective

Extract structured information from unstructured text and return only valid JSON.

---

## Prompt

You are an expert information extraction system.

Extract the following fields:

- name
- email
- age
- city

### Rules

1. Return only valid JSON.
2. Do not include explanations.
3. If a field is missing, return `null`.
4. Do not guess missing information.
5. Preserve the original values.

---

### Example 1

Input

"""
John Smith
Age: 26
Email: johnsmith@gmail.com
Lives in Chicago
"""

Output

```json
{
  "name": "John Smith",
  "email": "johnsmith@gmail.com",
  "age": 26,
  "city": "Chicago"
}
```

---

### Example 2

Input

"""
Maria Johnson
Email: maria@example.com
London
"""

Output

```json
{
  "name": "Maria Johnson",
  "email": "maria@example.com",
  "age": null,
  "city": "London"
}
```

---

### Now process this input

Input

"""
{{INPUT}}
"""