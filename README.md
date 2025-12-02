# Bug Fix: Notice Description Not Saving

## Problem
**Page:** Add New Notice (`http://localhost:5713/app/notices/add`)

When clicking the 'Save' button, the description field wasn't being saved. The form showed validation errors and prevented the API call from being made.

## Root Cause
TypeScript type error: The form field was defined as `'content'` but the allowed field types only included `'description'`. This caused a type mismatch that triggered validation errors and blocked form submission.
```typescript
// Error
Argument of type '"content"' is not assignable to parameter of type 
'"status" | "title" | "description" | "recipientType" | "recipientRole" | "firstField"'
```

## Solution
Changed the form field name from `'content'` to `'description'` to match the TypeScript type definition.
```typescript
// Before (Incorrect)
setValue("content", value)  // ❌ 'content' not in allowed types

// After (Fixed)
setValue("description", value)  // ✅ 'description' is valid
```

## Testing
✅ Form validation passes  
✅ Save button triggers API call successfully  
✅ Description saves correctly to database  
✅ No TypeScript errors  

## Files Modified
- `frontend/src/domains/notice/components/notice-form.tsx`

---

**Status:** ✅ Fixed  
**Date:** December 3, 2025