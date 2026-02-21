---
status: In Progress
log: "[[daily/2026/02/tasks/2026-02-21]]"
started: 2026-02-21 09:15
completed:
tasks: 1/3 done
links:
  - "[[daily/2026/02/2026-02-21]]"
---

# Add input validation to signup

## Tasks
1. Add email format validation to the signup form
2. Add password strength checks (min 8 chars, one number, one special)
3. Write tests for the validation logic

## Context
The signup form currently accepts any input. Users have reported getting
through with obviously invalid emails like "asdf". The form is in
`src/components/SignupForm.tsx` and validation should happen client-side
before the API call.

## Rules
- Don't push code
- Use branch yourname/signup-validation
