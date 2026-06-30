# Zero-Shot vs Few-Shot Comparison

| Feature | Zero-Shot | Few-Shot |
|---------|-----------|----------|
| Uses instructions only | ✅ | ❌ |
| Uses examples | ❌ | ✅ |
| Output format | JSON | JSON |
| Sample Input 1 | ✅ Correct | ✅ Correct |
| Sample Input 2 | ✅ Correct | ✅ Correct |

## Observation

For the simple test cases used in this project, both Zero-Shot and Few-Shot prompts produced the correct JSON output.

Few-Shot prompting is generally more reliable for complex or ambiguous inputs because the examples help guide the model toward the expected output format.