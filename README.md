# PowerShell Shared Mailbox Provisioning (Idempotent)

A single-file PowerShell script that **provisions and repairs** shared mailbox configuration in an **idempotent** way: it validates inputs, checks current state, skips what’s already correct, and applies only what’s missing.

> Design goal: **safe to re-run, validated at every step, and executable by humans without fear.**

## Why this exists
Shared mailbox configuration often becomes inconsistent over time due to:
- replication / provisioning delays
- partial execution of prior steps
- drift from standards (attributes, permissions, protocol settings)
- operator uncertainty (“did this actually apply?”)

This script is designed as a **converge-to-standard** workflow: run it once to configure, run it again to repair.

## What it does (high-level)
Given:
- shared mailbox UPN (e.g., `mailbox1@domain.com`)
- delegation group (e.g., `MailIn-Mailbox1`)
- optional Multi-Geo config (validated via CSV if available)

The script ensures:
1. Directory mailbox user object exists
2. Delegation group exists
3. Base attributes are compliant (naming / proxy addresses / etc.)
4. Replication gate is satisfied (optional wait animation)
5. Multi-Geo / location attributes are applied (optional)
6. License is assigned temporarily to trigger mailbox provisioning (optional org standard)
7. Mailbox exists in Exchange Online
8. Mailbox is converted to **Shared**
9. Delegation group is applied to **FullAccess** and **SendAs**
10. License is removed if required by standard
11. IMAP/MAPI settings match standard

## Safety features
- **Idempotent**: safe to re-run; only applies missing deltas
- **Validation-first**: refuses to proceed on invalid inputs
- **WhatIf support**: preview changes without applying them
- **Clear operator output**: step-by-step ✅ / 🛠️ / ⚠️ / ❌ feedback
- **Optional wait animation**: prevents “script hung” confusion during replication windows

## Usage

### Basic run
```powershell
.\Invoke-SharedMailboxProvisioning.ps1
Invoke-SharedMailboxProvisioning -MailboxUpn "mailbox1@domain.com" -DelegationGroup "MailIn-Mailbox1"
