# 1. Record architecture decisions

Date: 2026-11-29

## Status

Accepted

## Context

This repo builds inkOS with a stack of patches that must keep applying to each new upstream release. Choices about how the patches are laid out and what they add to the build (dependencies, patch order, base branches) are expensive to undo once several patches depend on them, so the reasons need to outlive the conversation in which they were made. Signing and hub policy already live in `../android-apps/doc/adr`; this log is for decisions that only concern inkOS-Patcher.

## Decision

We will keep Architecture Decision Records in `doc/adr/`, as described by Michael Nygard in "Documenting Architecture Decisions" (2011): one short record per significant decision, numbered, append-only, superseded rather than edited.

## Consequences

Anyone adding a patch or refreshing patches for a new inkOS release can read why the repo works the way it does. The cost is writing a record whenever a choice is costly to reverse, and keeping the index in `doc/adr/README.md` regenerated.
