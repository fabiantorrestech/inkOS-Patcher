# 2. Allow a patch to sit on one other patch

Date: 2026-11-29

## Status

Accepted

## Context

Until now every patch was one commit directly on an upstream tag such as `v0.6`, so each patch compiled on its own and could be refreshed for a new release without looking at the others. The app drawer lock and Launcher Profiles break that: the lock extends the `app-drawer-toggle` switch, the QR unlock method and the profiles both have to call the lock code, and profiles must respect the lock when they switch the drawer on or off. Copying the lock code into each patch would duplicate it and let the copies drift. Putting everything into one patch would mean a single upstream conflict blocks every feature in it, and the zxing dependency would ride along with features that do not need it.

## Decision

We will allow a patch to sit on exactly one other patch (stack depth 1). The lock and the confirmation are folded into `app-drawer-toggle`; `drawer-lock-qr` and `launcher-profiles` are each one commit on top of `patch/app-drawer-toggle`. A stacked patch's name must sort after its base, because CI applies `patches/*.patch` in name order with `git am -3`. `scripts/refresh-patch.sh` knows each stacked patch's base, rebases the stacked branch onto the refreshed base branch, and checks that the stacked branch is exactly one commit on top of it.

## Consequences

Shared code lives once, and the QR dependency stays out of the patches that do not need it. A new inkOS release now has an order: refresh the base patch first, then the patches that sit on it. A conflict in `app-drawer-toggle` blocks its two dependents until it is fixed. A stacked patch no longer builds on a bare upstream tag, so testing it alone means applying its base first. Allowing deeper stacks would make refreshes harder to reason about, so depth stays at one unless a later ADR changes it.
