# Design

Written against `main` at b23d141 and the device sign-in of OpenTodoApp/OpenTodo#3257 at fbbe367ed (routes
`POST /api/v1/device/sign-in`, `/api/v1/device/token`, `/api/v1/device/sign-out`). Names and limits there may still
change; everything OpenTodo-specific is in `internal/opentodo`.

## D1. The server is the device

**The browser never holds what signs in.** `POST /api/sign-in/opentodo` makes Family's server start a device sign-in at
OpenTodo. The server keeps the device code. The browser gets the short code, the link and how long they last, and an
`HttpOnly` cookie that names the attempt. `POST /api/sign-in/opentodo/wait` asks whether it is done; the server asks
OpenTodo then, no more often than OpenTodo's interval allows (`slow_down` makes it longer), and answers `waiting`,
`refused`, `expired` or signs the device in as `/api/sign-in/token` does.

- *Rejected: the browser polls OpenTodo.* The tokens would pass through the browser, which the product rules exclude,
  and OpenTodo is often not reachable from the phone at the address Family uses.
- *Rejected: the server polls on its own for ten minutes.* An abandoned attempt would keep asking OpenTodo. Asking only
  while a browser waits ends with the tab.

**Attempts live in memory**, at most 20 at a time and 5 a minute per address, on top of the limit on sign-in attempts.
A restart loses them and the screen offers to start again. Nothing is written until OpenTodo has handed out tokens.

**One question at a time for an attempt, and one result.** OpenTodo gives the tokens to exactly one poll and answers any
other with `invalid_grant`. Two tabs of a browser wait with the same cookie, and a page asks again when an answer did not
arrive. So only one request of an attempt asks OpenTodo, and the others wait for what it learns. A finished attempt keeps
its result for a minute, in memory only: whoever asks again gets the same sign-in and the same cookie, not a second device
and not a refusal.

**Coming back from OpenTodo.** A phone may drop the page while the person approves. `GET /api/status` tells a browser that
is signed out and has the cookie of a waiting attempt its code, its link and how long it lasts, and the screen goes on
waiting. No other browser learns that there is one.

**When OpenTodo has forgotten the attempt** (`invalid_grant`), because it was restarted or because its answer with the
tokens was lost on the way, the answer is `expired` and the screen offers to start again. In the second case OpenTodo
lists a sign-in whose tokens nobody has. This app cannot end it; the person can, in OpenTodo.

**The whole home shares OpenTodo's limits.** OpenTodo counts per address, and Family's server is one address for
everyone: 10 starts, 120 polls and renewals together, and 10 sign-outs a minute, and 20 pending sign-ins. Twenty waiting
attempts at the interval of 5 seconds would be 240 polls a minute and leave nothing for renewals, so all attempts
together ask at most 60 times a minute, and each waits a little longer when there are many. Renewals come only near the
end (D4). When OpenTodo answers 429 to a start, the screen says to try again in a moment; to a poll, the attempt goes on
waiting; to a renewal, see D4; to a sign-out, D9.

## D2. The name OpenTodo shows

OpenTodo's confirmation shows the name the device gives itself, marked as such. Family sends "OpenTodo Family, "
followed by the host of its own address and the device name the browser gave ("iPhone", "Kitchen"), if it gave one. The
host is the part a person can check against what they see in the address bar. OpenTodo removes control and invisible
characters and cuts the name to 100 bytes; the device name comes last, so it is what a long host cuts off.

## D3. Where the tokens live

Nothing new is stored in OpenTodo's tasks. In OpenTodo the sign-in appears in Settings with the signed-in apps and
devices, under the name of D2, where the person can end it.

`people` gets two columns: `renew` (the refresh token, sealed for the person like `token`) and `renew_at` (when the
access token ends, 0 for a token that does not end). `token` holds the access token.

**`token_id` holds an id that this app makes for the pair** and keeps through every renewal. It is never sent to OpenTodo,
where the access token has another id every hour and the pair is ended with the refresh token. Two places compare it to
know whether a person's sign-in is still the same: `Store.Create`, which returns the one it replaced so that it can be
ended, and `Store.SetApps`, which keeps a list of apps only for the sign-in it was read with. Left empty, every pair would
look like the one before: the older one would never be ended, and a list read with it could be kept for the new one.

**One sign-in in OpenTodo for each person**, shared by all their devices here, as today. A later one on another device, of
whatever kind, replaces it:

- A pair that is replaced is ended with its refresh token (D9), also when a password, a pasted token or "Make it" (which
  signs the owner in again) replaced it. Today `giveToken` ends the older one by its id, and `signInToken` ends none.
- An API token that a pair replaces stays valid in OpenTodo until the person revokes it there, as when a pasted token
  replaces one today: OpenTodo refuses to let a token limited to a workspace delete tokens (403 `token_restricted`).

## D4. Renewing

Every call to OpenTodo with a person's token goes through one place that renews first when less than a minute is left. A
caller asks it at each call, not once for a job, so that a long job does not end with its token.

- **One at a time per person.** OpenTodo ends a sign-in whose refresh token is used twice, so two renewals at once
  would sign the person out. A lock per person, and the second caller uses what the first got. Under the lock the pair is
  read from the database again, never taken from the caller: an open event stream (`live.go`) and a running job hold a
  person as they were hours ago, with a refresh token that is used up.
- **Saved before used.** The new pair is written and committed before the new access token is sent anywhere, and only over
  the pair that was renewed (`token_id`, D3), so that a late answer cannot overwrite a sign-in that took its place.
- **Also with nobody there.** A helper's link, a turn to give back and notifications act with a person's token while no
  browser is open; they renew the same way.
- **Every place that acts with a stored token.** Besides a person's own requests and the polling for whoever is looking,
  these are the turns given back (`turns.go`), what is closed when its day is over (`closeDays` in `meals.go`: meals,
  dates and appointments), following Mealie's plan (`FollowMealie`, every 15 minutes), saying where this app is for the
  person's list of apps (`tellApps` in `yourapps.go`) and the state of the connection (`connection.go`). Most of them skip
  a person whose token is refused, so a missed renewal there would show as a plan that quietly stops or an OpenTodo that
  "does not answer", not as an error. `Store.Tokens` therefore gives no bare access token to callers; they get one from
  the renewing place.
- **No answer: the same refresh token again, at the next call.** When OpenTodo does not answer a renewal, this app cannot
  know whether it arrived. It keeps the pair and says that OpenTodo does not answer, as for any other call. If the renewal
  had not arrived, the next one works and nobody notices that OpenTodo was being updated. If it had, OpenTodo sees a used
  refresh token, ends that sign-in, writes a reused token in its log and refuses: the person signs in again, and
  nothing stays listed in OpenTodo. The same happens when this machine stops between OpenTodo's answer and the write.
  - *Rejected: asking the person to sign in again at once.* Every restart of OpenTodo would sign out whoever was due.
- **Too many (429).** OpenTodo refuses before it looks at the token, so nothing is used up. The next call tries again.
- **Refused.** Only `invalid_grant` from the OpenTodo this home is connected to ends a pair here. The person is then asked
  to sign in again and the others are not affected, as for a revoked token today. An access token that OpenTodo refuses
  before its time, as after a clock was set back, is renewed once before that.

**When OpenTodo has moved.** Changing the address (`changeConnection`) looks for the home at the new one with the token of
whoever changes it. That is often long after the old address stopped answering, when the access token has ended and
cannot be renewed there. So when it has ended, it is renewed at the new address, and the new pair is saved before it is
used. A refusal there may come from another OpenTodo: it signs nobody out, and the answer is that this home is not in the
OpenTodo at that address, as today. Changing the address still needs the code from the server's log, and the new address
gets the person's refresh token where it gets their access token today.

## D5. Only the home's workspace, with full access

Family sends the access `full` and the home's workspace with the start request. The person can narrow both in OpenTodo
and widen neither (agreed in #17 and OpenTodoApp/OpenTodo#3215). A workspace shared with the person counts as theirs, so
every member of the home can approve, not only who owns the workspace.

- **Narrowed to only seeing.** The token response says what was granted (`scope`, `workspaces`). Anything other than
  `full` for exactly the home's workspace is refused, ended in OpenTodo at once and never stored. The screen says that
  the home needs to be able to change things, and offers to try again.
- **Someone who is not in the home.** OpenTodo tells them so and offers only Cancel, so Family sees a sign-in that was not
  approved. It cannot tell the two apart and says only that.
- **Checked all the same.** Family looks at what the token reaches and whom it belongs to, as for a pasted token, and does
  not rely on the response alone: a person can leave the home between approving and the next poll.

## D6. Someone sends you the link

The risk of every device flow: a stranger presses "Sign in with OpenTodo" on their own device and sends OpenTodo's link
to someone of the home, whose approval signs the stranger in.

- OpenTodo's confirmation shows the code large, above the name of D2, and asks whether the device shows the same one, also
  when the QR code filled it in. It says to continue only for a device in front of you, and approving needs a session that
  was confirmed within the last ten minutes, so a link out of nowhere asks for the password first.
- Family shows the same code, in the largest letters on the screen, before it opens OpenTodo, while it waits and beside
  the QR code: without it there is nothing to compare.
- **Starting is allowed from the home's network** (`fromHome`, as for the setup code), as asked for in #17. From anywhere
  else it is allowed only when Settings → The home → OpenTodo → "Sign in with OpenTodo from outside the home" is on. It is
  off at first, and off again when the connection is ended. `fromHome` believes no forwarded address, so behind any
  reverse proxy every request counts as from outside, also at home. Such a home turns it on; `docs/install.md` says so,
  and the setting says that it is needed there.
- **Whoever may change people may turn it on**, on a device of their own, as for Mealie and the look of the home. It needs
  no code from the server's log, unlike the address: it sends nobody's access anywhere, and what it lets someone start
  still needs the approval of a person of the home.
- The limits of D1 keep the codes few.

## D7. The link people open

OpenTodo makes the link from `OPENTODO_BASE_URL`, and without it from the address the caller used. In the usual
installation Family calls `http://opentodo:8080`, a name no phone can open, and that is what the QR code would carry.

Family already knows where people open OpenTodo (`link` in `internal/server/connection.go`). It keeps the path and the
code of OpenTodo's link and chooses the address in front, the first that applies:

1. `OTF_OPENTODO_LINK`, when it is set.
2. The address in OpenTodo's link, when it is not the one Family called: then `OPENTODO_BASE_URL` is set.
3. What `link` gives: the port of `OTF_OPENTODO_PORT` on the host this app was opened at, or the address Family uses when
   it is one others can open.
4. None: the sign-in is not started, and the screen offers the other ways. The log says which setting is missing.

A link whose path is not OpenTodo's `/device` is not shown and the start fails.

- *Rejected: always the link as it came.* The compose file of this project would show a QR code that opens nothing.
- *Rejected: asking for `OPENTODO_BASE_URL` everywhere.* It is right behind a name of its own, and the docs say so, but a
  home that opens both apps by the address of the machine has no single one to give.

## D8. When the button is there

Family asks OpenTodo's `/api/v1/health`, which carries the same as `/healthz`, whether it says `"device_sign_in": true`:
when it starts, when the connection is looked at or changed, and every ten minutes, or every half minute until it has
answered once. Asking only at the start would not do: the compose file of this project starts OpenTodo after Family, and
an OpenTodo that is updated later would get the button only after a restart here. Missing or `false` (an older OpenTodo, a
demo) means no; when OpenTodo does not answer, what was known stays. `GET /api/status` says so to a signed-out browser
without asking OpenTodo, and the screen shows the button. Otherwise the screen is today's.

## D9. Ending it in OpenTodo

Wherever this app forgets a person's pair, it ends it with `POST /api/v1/device/sign-out` and the refresh token: the last
device signed out (`signOut`, `endDevice`), nobody came for 90 days (`EndExpired`), taken out of the home
(`RemovePerson`), a helper's link stopped that was the maker's last sign-in (`endHelper`), another sign-in in its place
(D3), an approval that was refused here (D5), and the connection ended (`endConnection`). All of them but the replaced and
the refused one go through `leaveApps` today, which takes the app off the person's list of apps: that is the place for it.
For a pair, ending it is enough, because OpenTodo drops a device's entry with the device. It needs no renewal first: the
refresh token will do, also one whose last renewal got no answer.

- **Ten a minute.** OpenTodo refuses more from one address, and ending the connection ends everyone's at once. What it
  refuses with 429 stays in memory and is ended a minute later, ten at a time. Nothing is written to disk for it, because
  whoever ends the connection wants this app to forget. The log says how many are left; if this server stops before they
  are done, they stay listed in OpenTodo until each person ends theirs there.
- **OpenTodo does not say whether a token was still good**: it answers 204 for every one. So this app knows that OpenTodo
  answered, not that something was ended.
- **OpenTodo does not answer.** The device is signed out here all the same, and the screen says that the sign-in may still
  be listed in OpenTodo.

## What a password still does

Signing in with the password also makes what a newer version of this app needs in OpenTodo (`Renew`), and gives the lists
that are for everyone to whoever joined since (`RenewLists`). Both need the password session. Signing in by approving does
neither, as a pasted token does not today. It becomes the main action, so this happens less often by itself. Nothing is
stuck: "Make it" where a list is missing, sharing a list and adding someone ask for the password or an admin token, as
today. `docs/server.md` and `docs/troubleshooting.md` no longer say that signing in again is enough.

## What `SECURITY.md` says

Besides the link someone sends you (D6):

- For a person who signed in by approving, this server holds a pair: a token for an hour and one that renews it. Whoever
  has the second has that person's access to the home's workspace until the sign-in is ended in OpenTodo or here.
- **When OpenTodo's address is `http`, both cross the network between this server and OpenTodo in clear text**: the first
  with every call, the second when it is given, used and ended. So does the device code of a waiting sign-in. Whoever can
  read that network can take over the person's access. In the compose file of this project it is a network inside one
  machine; between two machines, use https. When someone uses a copied refresh token, OpenTodo ends the sign-in as soon as
  this server uses the same one, or the other way round.
- Signing out on a last device, and disconnecting the home, end a pair in OpenTodo. What the file says today, that the
  token stays valid until it is revoked there, stays true for a token made with a password or pasted, also after a pair
  took its place (D3).
- Attempts, and what is left to end after ten a minute, are in memory only.

## The screen

One main action: **Sign in with OpenTodo**. The password and "Use a token instead" move under "Another way".

- **390 px:** the button; after a tap the code in large letters, "Open OpenTodo" as the main action, and "Scan with
  another phone" that shows the QR code below the code. While it waits: the code, "Waiting for you in OpenTodo", and
  Cancel. Back from OpenTodo, it is the same screen, or Today when the person has approved.
- **Tablet:** the QR code on the left, the code and "or open OpenTodo here" on the right, with the same waiting line.
- On the tablet the person is in as themselves; making it a screen for the whole home stays in Settings (a second change
  brings it into this step, with its own confirmation).
- When the time is over: "That took too long" and "Try again", never a red state.

Light and dark follow the home's look, as the rest of the sign-in screen. No new dependency: the QR code is the one of
"Add a phone".

## Settled in #17

On 2026-12-21: device sign-in and not a redirect with a registered client; the device names the workspace; the code is
shown large before the link is opened, and starting is allowed only from the home's network unless someone already signed
in turns it on; a screen for the whole home comes in a second change.

Changed since then, 2026-12-29, after the review of OpenTodoApp/OpenTodo#3257 and the changes on `main` here: one result
for two questions (D1), an id for the pair (D3), trying a renewal again and an OpenTodo that moved (D4), who turns on
the setting (D6), asking again whether OpenTodo has it (D8), ending pairs within OpenTodo's new limit (D9), and what
`SECURITY.md` says.
