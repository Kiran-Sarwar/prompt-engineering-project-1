# Zero-Shot Prompt

## Objective

Extract structured information from unstructured text and return the result as valid JSON only.

---

## Prompt

You are an expert information extraction system.

Your task is to extract the following fields from the input text:

- name
- email
- age
- city

### Rules

1. Return **only** valid JSON.
2. Do not include explanations or extra text.
3. If a field is missing, return `null`.
4. Do not invent information.
5. Preserve the original values from the input.
6. Use this exact JSON structure:

```json
{
  "name": "",
  "email": "",
  "age": null,
  "city": ""
}
```

### Input

"""
{{INPUT}}
"""