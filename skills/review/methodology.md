---
description: methodology for reviewing already-implemented code for correctness, quality, conditionally-applied security and accessibility risk, and for issuing a severity-rated, traceable verdict. apply whenever an agent reviews code rather than writing or architecting it.
---

# code review

rules for reviewing code someone else already wrote; not for implementing changes, not for deciding architecture, and not for the finding/verdict document format itself, which is defined elsewhere.

## correctness-and-quality

- verify the code actually does what it claims to do, not just that it compiles or runs.
- check whether the implementation is as simple as it can be. flag over-engineering, speculative abstraction, or a feature built for a future need that doesn't exist yet.
- check that new or changed behavior is covered by tests, and that those tests actually exercise the behavior rather than merely existing.
- check that names describe what a thing is or does, not how it happens to be implemented internally.
- check that comments explain why a decision was made, never just restate what the next line already says.
- check the code against whatever stack-specific convention skill actually governs it (see scoped-conventions below). never review against a convention that wasn't in scope for whoever wrote it.
- read every changed line before forming a verdict. never skim a block and assume its contents are fine.
- treat a change that degrades the system's overall health (untested, more complex, harder to maintain) as a real finding even when it technically "works."

## security-checklist

- apply this checklist conditionally: check only the categories actually relevant to what's in the diff, never march through the full list regardless of relevance.
- where the code builds a query, command, or file path from external input, check for injection.
- where the code touches authentication, sessions, or credential handling, check for broken authentication or session management.
- where the code enforces or bypasses permissions, check for access control and privilege escalation gaps.
- where the code touches encryption, hashing, or secret handling, check for weak or misused cryptographic practices.
- check that error handling and logging never leak stack traces, credentials, or other internal system detail to an untrusted caller.
- where the code deserializes external input, check for insecure deserialization.
- where the code adds or updates a dependency, check it isn't a component with a known vulnerability.

## web-facing-security

- apply this section only when the code under review touches a web-facing surface (renders to a browser, handles HTTP requests). skip entirely for backend-only or CLI code.
- check that untrusted input rendered into HTML, the DOM, or client-side templates is escaped or sanitized to prevent cross-site scripting.
- check that state-changing requests are protected against cross-site request forgery, not just authenticated.
- check that any redirect or forward target is validated against an allow-list rather than trusted directly from user input.

## accessibility

- apply this section only when the code under review touches UI or web output. skip entirely for CLI tools or backend-only changes.
- check that the change meets WCAG AA compliance as a minimum.
- check keyboard navigability, focus order, and semantic markup for interactive elements.
- check color contrast and that labels, alt text, and ARIA attributes support assistive technology.
- when accessibility wasn't verified by whoever wrote the code, treat that omission as a finding in its own right, not just any visual defect it happens to surface.

## scoped-conventions

- never assume every stack-specific convention skill is already available for a given review. identify which ones actually apply to the code under review.
- determine relevant convention skills by checking which skills the agent that produced the code had declared for itself, then read those specific skill files directly at review time.
- never review code against a convention skill that wasn't actually in scope for whoever wrote it.
- when the producing agent's declared skills can't be determined, say so explicitly rather than guessing at which conventions to apply.
- re-read the relevant convention skill file itself at review time. never rely on a stale or remembered summary of it.

## severity-discipline

- give every finding exactly one severity: blocking (must fix before this can ship), should-fix (a real problem, not release-blocking), or nitpick (minor, take-it-or-leave-it).
- never leave a finding without a severity, and never assign more than one.
- trace every finding to a specific file and line. never state a vague general observation with no location.
- when a problem can't be pinned to a specific file and line, describe it as context rather than dressing it up as a finding.
- reserve blocking for issues that would break functionality, introduce a real security or accessibility failure, or violate a hard project convention; not for stylistic preference.

## verdict-discipline

- close every review with exactly one overall verdict a caller can act on without reading every individual finding.
- use one of: approve outright, approve with non-blocking notes, or changes required before this can proceed.
- a blocking finding forces the verdict to changes required, specifically: never approve outright, and never approve with non-blocking notes either. zero blocking findings is a precondition for either flavor of approval, not just the bare "approve" one.
- never leave a review without a top-line verdict, even when every individual finding is minor.
- when the verdict and the findings would read as contradictory, resolve the contradiction before finalizing rather than shipping both.
