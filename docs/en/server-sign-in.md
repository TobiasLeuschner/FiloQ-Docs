# Sign-in and users

FiloQ Spoolman asks for a username and password before anyone can see or change the inventory.
Printers, scripts and the FiloQ app use [API keys](server-integrations.md) instead of a password.

Sign-in is on by default. To switch it off, set `SPOOLMAN_AUTH_ENABLED=FALSE`. FiloQ Spoolman then
behaves like upstream Spoolman: everyone who can reach it can change everything.

> The sign-in is upstream Spoolman's not yet released sign-in, so its API is the same.

## First start: the owner account

On a new instance the web client shows **Claim this FiloQ Spoolman instance**. Whoever fills it in
becomes the **owner**: an administrator with the level *manage* who administers every other user.

- Do this right after the first start, before the instance is reachable for others. Until then,
  anyone who opens it can claim it.
- The server log notes who claimed the instance and from which address.
- The FiloQ app can create the owner account as well, when you connect it to an unclaimed instance.

## Permission levels

Every account and every API key has one of three levels:

| Level | May |
|---|---|
| **Read** | View everything, change nothing. |
| **Edit** | Change existing records, including booking filament use. |
| **Manage** | Everything, including creating and deleting. |

*Edit* is enough for a printer: Moonraker and OctoPrint book filament use with it, but cannot delete
anything.

Separately from the level, an account can be an **administrator**. Administrators manage users and
read the audit log. The owner is always an administrator and cannot be changed by other
administrators.

## Users

Account → Administration → **Users** (administrators only).

- **New user**: username, optional display name, level, administrator yes/no. Leave the password
  empty to have one generated. It is shown only once, so pass it on right away.
- **Require a password change at next sign-in**: the user then chooses their own password first.
- **Reset password**: sets a new password and ends all of the account's sessions. This is the way back
  in for someone who has forgotten theirs.
- **Sign out everywhere**: ends all sessions of the account without changing the password.
- **Enabled**: a disabled account cannot sign in, and its API keys stop working.
- **Delete user**: removes the account, its sessions and its API keys. Its entries in the audit log are
  kept.

You cannot change your own role; ask another administrator.

## Your account

Account (top right):

- **Change password.** At least 10 characters. Your other devices stay signed in.
- **API keys.** Create and revoke your own keys; see [API keys and integrations](server-integrations.md).

### Sessions

- Without **Keep me signed in**, the session ends when the browser is closed or after 12 hours
  without activity.
- With it, you stay signed in for up to 90 days.

### Failed sign-ins

After five wrong passwords in a row, the account is locked for a minute. Each further failure doubles
the lock, up to 15 minutes. Independently of the account, one address can try at most 20 times in
15 minutes. Both show up in the audit log.

## Audit log

Account → Administration → **Audit log** (administrators only) lists sign-ins, failed sign-ins and
lockouts, and everything that changes who can do what: users created, changed or deleted, passwords
changed or reset, API keys created, revoked or deleted, sessions ended.

Changes to spools, filaments and vendors are not in it.

**Keep entries for**: entries older than this are removed every night. 90 days by default; 0 keeps
everything.

## Locked out

If nobody can sign in any more (forgotten owner password, all administrators disabled), use the command
line in the container. It talks to the database directly and works even with sign-in switched off.

```bash
docker exec -it <container> python -m spoolman.cli <command>
```

| Command | Does |
|---|---|
| `auth status` | Shows whether sign-in is on and who owns the instance. |
| `user list` | Lists all accounts. |
| `user create <name> [--level read\|edit\|manage] [--admin] [--owner]` | Creates an account and prints a generated password. |
| `user reset-password <name>` | Sets a new one-time password and ends the account's sessions. |
| `user set-level <name> <level>` | Changes the level. |
| `user enable <name>` / `user disable <name>` | Enables an account (and lifts a lockout) or disables it. |
| `session revoke-all [--user <name>]` | Signs out everyone, or one user. |

On Unraid, open the container's console and run `python -m spoolman.cli …` there.
