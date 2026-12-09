Part of #{parent}. Read the parent for the decisions and their reasons.

Run /code-review over the PRs linked from #{parent}. Add each finding as a comment on #{hardening}, with the file, the problem and why it matters.

Then sort every comment on #{hardening}, the ones that build agents added included. Reply to each with "fix" or "skip, because <reason>". Fix nothing in this ticket.

Done when every comment on #{hardening} has a reply. This ticket closes without a PR.
