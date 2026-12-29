# Sign in with OpenTodo

## Why

A member whose OpenTodo account signs in with single sign-on has no password (#1). To get into Family they open
OpenTodo, make a token limited to the home's workspace with full access, and paste it. Less technical people of a home do
not manage that alone. On the kitchen tablet someone types a password or pastes a token on a screen everyone uses.

OpenTodo's device sign-in (agreed in OpenTodoApp/OpenTodo#3215, proposed in OpenTodoApp/OpenTodo#3257) lets a device ask to be signed in and a
person approve it in OpenTodo, with whatever way of signing in OpenTodo has. Family's server can be that device. Agreed
in #17.

## What Changes

- **"Sign in with OpenTodo"** on the sign-in screen, when the connected OpenTodo has device sign-in. Family asks OpenTodo
  to start a sign-in for the home's workspace and shows a short code.
- **On a phone or a computer** the person opens OpenTodo from there, signs in as they always do, compares the code and
  approves. **On a tablet**, or wherever signing in to OpenTodo is not wanted, the same link is a QR code to scan with a
  phone, with the code beside it. The tablet is then in as that person.
- **Family's server receives the tokens**, checks them as it checks a pasted token (only the home's workspace, can
  change things, the person is in the home) and signs the device in. No token and no secret of the sign-in reaches the
  browser.
- **The stored token becomes a pair**: one that lasts an hour and one that renews it. Family renews by itself, also for
  what it does while nobody has the app open (a helper's link, a turn given back, notifications). An OpenTodo that is
  being updated, or that moved to another address, signs nobody out.
- **Signing out the last device** of a person ends the sign-in in OpenTodo too, and so does everything else after which
  the app forgets it: 90 days without use, being taken out of the home, another sign-in in its place, ending the connection.
- **From outside the home's network** it works only when someone who may change the home's people has turned that on.
- The password and the pasted token stay as they are.

Not **BREAKING**: no new minimum OpenTodo version. With an OpenTodo that has no device sign-in nothing changes.

Advances stage 0.4 of `PLAN.md` ("si installa ovunque"): a home whose accounts have no password needs no token made by
hand.

## Out of scope

- Signing a screen in for the whole home in the same step. It is a second change with a confirmation of its own ("this
  device is for the whole home"), because an approved phishing link would open a session for the whole home (#17). Until
  then a person signs in on the tablet and turns it into a shared screen in Settings, as today.
- Connecting the home, sharing a list and adding people without the password or an admin token: a device never gets
  admin access in OpenTodo.
- A redirect with a registered client ("OAuth"), which OpenTodo does not offer for its REST API.
- Pairing a new device from one that is already signed in here, without OpenTodo.
- The native apps' own screens: they show the page, so they get this with it. A link to OpenTodo opens in the browser there
  already.
- What signing in with the password does on the side (making a list that a new version needs, giving lists for everyone to
  whoever joined since): it needs the password, as today.
- Revoking a person's older API token when they first sign in this way: OpenTodo does not let Family do it. The docs say so.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `sign-in`: sign in by approving in OpenTodo; tokens that renew themselves.

## Impact

`internal/opentodo` (start, poll, renew, end), `internal/store` (two columns on `people`), `internal/server` (two routes
for the sign-in and one for the setting, renewing before a call, ending pairs, changing the address, the list of a person's
apps), `internal/household` (what runs without anyone asking gets its token from the renewing place), the sign-in screen,
Settings → The home → OpenTodo, `SECURITY.md`, `docs/using.md`, `docs/install.md`, `docs/server.md`,
`docs/troubleshooting.md`, `CHANGELOG.md`. No dependency: the QR code is the one of "Add a phone" (`web/src/ui/qr.ts`).

Depends on OpenTodoApp/OpenTodo#3257 being agreed, built and released. Compared with it at fbbe367ed on 2026-12-29.
