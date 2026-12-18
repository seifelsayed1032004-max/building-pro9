# 03 · Let the database say no

*December 2026*

Most apps hide buttons to control who can do what. A cashier doesn't see the "Accounts" menu, so the cashier can't open the accounts. Until someone copies a link, or calls the API directly.

In our apps, **the database itself decides**. The screens hide things for comfort; Postgres refuses for safety.

## Row Level Security

Postgres can attach a policy to every table: a condition that each row must pass before a user can read or change it. We switch it on for every table, with no exceptions, and the app never uses the key that bypasses it.

The policies all ask one question through a single function:

```sql
core.can('core.staff', tenant_id)            -- may this user manage staff here?
core.can('core.devices', tenant_id, branch)  -- ...in this branch?
```

## Capabilities, not role names

A permission is a **capability** like `core.staff` or `accounting.view`. A role (owner, manager, cashier, waiter...) is just a set of capabilities stored in a table. The code never checks "is this a manager?". It checks "can this user do X?".

That means changing who sees what is editing rows, not shipping code. It also lets a manager be limited to one branch: the membership row carries a branch, and `can()` respects it.

One more rule sits inside `can()`: the capability's module must be switched on for that customer. A café that doesn't have the restaurant module can't reach restaurant data, even as the owner.

## Some rules don't fit in a policy

A few rules are about *changes*, not rows, so they live in server functions:

- Only an owner can make or remove an owner.
- The last owner can never be demoted.
- The audit log is append-only: a trigger rejects every update and delete, for everyone.
- The event outbox has no client access at all.

## Proving it

Each rule has a test that signs in as different people and tries to break it: an owner looking at another company, a cashier promoting themselves or adding a branch, a manager demoting the owner, a branch manager adding a till in someone else's branch. The test run applies every migration twice (to prove they are safe to re-run) and then runs all the checks. Today that is 34 checks.

A passing test suite only means something if it can fail. So we opened a hole on purpose (one policy changed to "anyone can read memberships") and ran it again. It failed straight away on *"cashier sees only their own membership"*. Then we closed the hole.

This is also what will make our AI assistant safe. Every tool the assistant uses runs as the person asking. If a camera monitor asks about salaries, the database refuses, whatever the prompt says.

**Lesson:** put the lock on the vault, not on the hallway door.
