# Keep context changes scoped to the intended account

A developer switching accounts needs to check what is active before
clearing a setting. A stray positional name can suggest a narrower scope
than the operation supports.

## v0.3.0

Reject `cctx --unset work` and `cctx --current work` before reading state.
Use `cctx --account work --current` for an account. Verify both invalid
forms and both account-scoped forms without logging in.

## Next

Preview a switch using only the account and context names. Test that no
configuration files change and no environment secrets reach stdout.
Add recovery guidance for stale previous-context pointers before adding
more account mutation commands.
