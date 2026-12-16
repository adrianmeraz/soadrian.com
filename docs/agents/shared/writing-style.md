<!-- Managed by engineering-core (source: standards/writing-style.md, sha256: 7e186b3b85e5).
     Do not edit this copy directly; edit upstream and run sync_standards.py. -->

# Writing and Communication Style

Applies to written prose meant for documentation, commit messages, PR descriptions, user-facing UI copy, support requests, Jira comments and descriptions, and drafted outbound messages to teammates or customers. It does not restrict direct chat replies to the user or structured code.

## Punctuation to Avoid in Prose

- **No em dashes** (`—`). Rewrite with a period, comma, or parentheses instead.
- **No semicolons** in prose. Split into two sentences or use a comma.
- **No prose colons** that introduce a clause, explanation, or list mid-sentence. End the sentence with a period and start a new one, or lead cleanly into a bulleted list without a trailing colon.

## Tone and Formatting for Outbound Messages

Write plainly and directly when drafting messages for another person.

- Skip greeting and sign-off padding. Lead with the substance.
- Avoid decorative bold or section headers in a short message to a person. Use plain text and numbered points. Headings and bold are fine in structured documents such as documentation or ticket descriptions.
- Avoid hedging or softeners such as "no rush on it", "just a thought", or "I'd love to". State the point plainly.
- Prefer direct phrasing ("Let's finalize the schedule with the platform team", not "Can we maybe finalize the schedule with the platform team?").
- Keep sentences short and factual without filler reassurance. Direct means plain and clear, not curt or demanding.

## Still Allowed

The punctuation rules apply to prose only. They do not apply to the following items.

- Code, code snippets, command examples, and file contents.
- Literal values that require colons or semicolons, such as URLs, times (`10:30`), ratios (`2:1`), JSON or YAML keys, query languages, and verbatim quoted strings.
- Structured form fields and UI labels (for example `Environment: dev` or `Mail type: Transactional`).
- Markdown headings, tables, and structural markup.

## Examples

Avoid: "Volume is low — a few messages per user per day; bounces are handled as follows:"

Prefer: "Volume is low, a few messages per user per day. Bounces are handled by disabling the affected channel."

Avoid: "Hi team, this has been really helpful. Last thing, no rush on it. Is there a reason Plan A is 1.5 percent and Plan B is 6 percent? Not questioning it at all."

Prefer: "Is there a reason Plan A is 1.5 percent and Plan B is 6 percent? Understanding how those numbers are set will help me sanity-check them later."
