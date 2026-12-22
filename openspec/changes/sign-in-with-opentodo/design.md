# Design

Written against `main` at bd02cbc81 and the device sign-in of OpenTodoApp/OpenTodo#3257 (routes
`POST /api/v1/device/sign-in`, `/api/v1/device/token`, `/api/v1/device/sign-out`). Names and limits there may still
change; everything OpenTodo-specific is in `internal/opentodo`.

## D1. The server is the device

**The browser never holds what signs in.** `POST /api/sign-in/opentodo` makes Family's server start a device sign-in at
OpenTodo. The server keeps the device code. The browser gets the short code, the link and how long they last, and an
`HttpOnly` cookie that names the attempt. `POST /api/sign-in/opentodo/wait` asks whether it is done; the server asks
OpenTodo then, no more often than OpenTodo's interval allows, and answers `waiting`, `refused`, `expired` or signs the
device in as `/api/sign-in/token` does.

- *Rejected: the browser polls OpenTodo.* The tokens would pass through the browser, which the product rules exclude,
  and OpenTodo is often not reachable from the phone at the address Family uses.
- *Rejected: the server polls on its own for ten minutes.* An abandoned attempt would keep asking OpenTodo. Asking only
  while a browser waits ends with the tab.

**Attempts live in memory**, at most 20 at a time and 5 a minute per address, on top of the limit on sign-in attempts.
A restart loses them and the screen offers to start again. Nothing is written until OpenTodo has handed out tokens.

**The whole home shares OpenTodo's limits.** OpenTodo counts per address, and Family's server is one address for everyone:
10 starts and 120 polls and renewals a minute, 20 pending sign-ins. The interval of 5 seconds and renewing only near the
end (D4) stay well below that for a home. When OpenTodo answers 429 to a start, the screen says to try again in a moment;
to a poll, the attempt goes on waiting.

## D2. The name OpenTodo shows

OpenTodo's confirmation shows the name the device gives itself. Family sends "OpenTodoFamily, " followed by the host of
its own address and the device name the browser gave ("iPhone", "Kitchen"), cut to OpenTodo's 100 bytes. The host is the
part a person can check against what they see in the address bar.

## D3. Where the tokens live

Nothing new is stored in OpenTodo's tasks. In OpenTodo the sign-in appears in Settings with the signed-in apps and
devices, under the name of D2, where the person can end it.

`people` gets two columns: `renew` (the refresh token, sealed for the person like `token`) and `renew_at` (when the
access token ends, 0 for a token that does not end). `token` holds the access token and `token_id` stays empty for a
pair, because the pair is ended with the refresh token, not by id. A person still has one sign-in in OpenTodo, shared
by all their devices here, as today: a later sign-in on another device replaces it and ends the older one.

## D4. Renewing

Every call to OpenTodo with a person's token goes through one place that renews first when less than a minute is left.

- **One at a time per person.** OpenTodo ends a sign-in whose refresh token is used twice, so two renewals at once
  would sign the person out. A lock per person, and the second caller uses what the first got.
- **Saved before used.** The new pair is written and committed before the new access token is sent anywhere. If the
  machine stops between OpenTodo's answer and the write, the person signs in again; this cannot be closed from here.
- **Also with nobody there.** A helper's link, a turn to give back and notifications act with a person's token while no
  browser is open; they renew the same way.
- **Every place that acts with a stored token.** Besides a person's own requests these are the turns given back
  (`turns.go`), the day's meals ticked off (`meals.go`) and following Mealie's plan (`FollowMealie`, every 15 minutes).
  The last one skips a person whose token is refused, so a missed renewal there would show as a plan that quietly stops,
  not as an error. `Store.Tokens` therefore gives no bare access token to callers; they get one from the renewing place.
- **An answer that gets lost.** OpenTodo ends a sign-in when a used refresh token comes again, on purpose without a
  grace period. When the answer to a renewal does not arrive, the person signs in again. A renewal is not repeated by
  itself.
- **Refused.** When OpenTodo no longer accepts the refresh token, the person is asked to sign in again and the others
  are not affected, as for a revoked token today.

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

- OpenTodo's confirmation shows the code and the name of D2 and says to continue only for a device in front of you.
- Family shows the same code, large, before it opens OpenTodo and while it waits.
- **Starting is allowed from the home's network** (`fromHome`, as for the setup code), as asked for in #17. From anywhere
  else it is allowed only when Settings → OpenTodo → "Sign in with OpenTodo from outside the home" is on; whoever may
  change the connection may change it. It is off at first. `fromHome` believes no forwarded address, so behind any
  reverse proxy every request counts as from outside, also at home. Such a home turns it on;
  `docs/install.md` says so, and the setting says that it is needed there.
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

Family asks OpenTodo's `/healthz` when it starts and when the connection is checked, and remembers whether it says
`"device_sign_in": true`. Missing or `false` (an older OpenTodo, a demo) means no.
`GET /api/status` then says so to a signed-out browser, and the screen shows the button. Otherwise the screen is today's.

## The screen

One main action: **Sign in with OpenTodo**. The password and "Use a token instead" move under "Another way".

- **390 px:** the button; after a tap the code in large letters, "Open OpenTodo" as the main action, and "Scan with
  another phone" that shows the QR code. While it waits: the code, "Waiting for you in OpenTodo", and Cancel.
- **Tablet:** the QR code on the left, the code and "or open OpenTodo here" on the right, with the same waiting line.
- On the tablet the person is in as themselves; making it a screen for the whole home stays in Settings (a second change
  brings it into this step, with its own confirmation).
- When the time is over: "That took too long" and "Try again", never a red state.

Light and dark follow the home's look, as the rest of the sign-in screen.

## Settled in #17

On 2026-12-21: device sign-in and not a redirect with a registered client; the device names the workspace; the code is
shown large before the link is opened, and starting is allowed only from the home's network unless someone already signed
in turns it on; a screen for the whole home comes in a second change.
