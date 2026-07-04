---
description: form composition conventions for shadcn/ui Form component with react-hook-form and zod validation.
---

# shadcn-ui forms

apply when building forms with the shadcn/ui `Form` component, react-hook-form, and zod.

## forms-setup

- always use the shadcn `Form` component as the root form wrapper; never use react-hook-form directly without shadcn form primitives
- define the zod schema before writing the form component; it is the source of truth for shape and validation
- derive the form type with `z.infer<typeof schema>`; never write a separate TypeScript type for form values
- initialise `useForm` from react-hook-form with `zodResolver` from `@hookform/resolvers/zod`

## field-composition

- wrap every input with `FormField`, `FormItem`, `FormLabel`, `FormControl`, and `FormMessage` in that nesting order
- always pair `FormLabel` with its `FormControl`; never render a label without an associated control
- use `FormDescription` for helper text; never use raw `<p>` or `<span>` for form hints
- access field value and handlers through the `field` object from the `FormField` render prop; never call `register` directly

## validation

- define all validation in the zod schema; never add validation logic inside the component
- use `mode: 'onBlur'` as the default validation trigger; switch to `onChange` only when real-time feedback is required
- surface all field errors via `FormMessage`; never read `formState.errors` manually in JSX
- use `.refine` or `.superRefine` on the zod schema for cross-field validation; never handle this in the component

## submission

- always wrap the submit handler with `form.handleSubmit`; never attach raw event handlers to the form element
- disable the submit button while `formState.isSubmitting` is true
- reset with `form.reset()` after successful submission unless UX requires otherwise
- never mutate field values directly; always use `form.setValue` for programmatic changes
