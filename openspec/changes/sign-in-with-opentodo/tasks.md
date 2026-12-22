# Tasks

## 1. Agree on the direction

- [x] 1.1 The maintainer answers #17: the direction, the workspace, the home's network, shared screens. Verify: `design.md`, "Settled in #17".
- [ ] 1.2 OpenTodoApp/OpenTodo#3257 is agreed, compared with D1, D5, D7 and D8 once more, and released; note its version in `docs/install.md` as what the button needs. Verify: the contract tests of 2.1 run against that release.
- [ ] 1.3 Draw the sign-in screen at 390 px and on the tablet, light and dark, started, waiting, refused and too late. Verify: looked at by the maintainer before 3.1.

## 2. Server

- [ ] 2.1 `internal/opentodo`: start a device sign-in, ask for its tokens, renew, end, and read from `/healthz` whether OpenTodo has it. Verify: contract tests with a real OpenTodo, including a cancelled and an expired one and a refresh token used twice.
- [ ] 2.2 `internal/store`: `renew` and `renew_at` on `people`, sealed like `token`; `Store.Tokens` hands out no bare access token (D4); the migration leaves existing sign-ins as they are. Verify: `go test ./internal/store` with a database of the release before.
- [ ] 2.3 Renewing before a call, one at a time per person, saved before used (D4). Verify: `go test -race ./internal/server` with forty calls at once on an ended access token: OpenTodo's double sees one renewal; a refused renewal signs only that person out.
- [ ] 2.4 `POST /api/sign-in/opentodo` and `/wait` (D1), with the link people can open (D7), the checks of a pasted token and ending what is refused (D5). Verify: server tests for every scenario of the first requirement, signed out, another browser's attempt, OpenTodo unreachable, the limits, a 429 from OpenTodo, a narrowed access, the link with `OTF_OPENTODO_LINK`, with `OTF_OPENTODO_PORT`, with `OPENTODO_BASE_URL`, with none of them and with a foreign path; nothing secret in the answer or the log.
- [ ] 2.5 From outside the home only when turned on (D6), with the setting in the connection's routes. Verify: server tests from a home address and from outside, through a proxy, on and off, by someone who may not and by a shared screen.
- [ ] 2.6 Signing out the last device and ending the connection end the sign-in in OpenTodo. Verify: server tests with OpenTodo reachable and not.
- [ ] 2.7 A helper's link, turns given back, the day's meals, Mealie's plan and notifications renew too. Verify: a test for each with the clock moved two hours on.

## 3. Web

- [ ] 3.1 The sign-in screen: the button, the code, "Open OpenTodo", the QR code, waiting, refused, too late; the password and the token under "Another way". Verify: `npm run check`; looked at on phone and tablet, light and dark.
- [ ] 3.2 Settings → OpenTodo: "Sign in with OpenTodo from outside the home", only for who may change the connection. Verify: `npm run check`; looked at on phone and tablet, light and dark.
- [ ] 3.3 English, Italian and German for the new lines. Verify: `npm run check`; each new key is in all three files.
- [ ] 3.4 Live test with an OpenTodo that signs in only with single sign-on. Verify: an account without a password signs in on a phone and, by scanning, on a tablet, stays in over two hours, and is gone from OpenTodo after signing out.

## 4. Docs and release

- [ ] 4.1 `SECURITY.md` (the link someone sends you, what is stored), `docs/using.md` (signing in, the kitchen tablet), `docs/install.md` (accounts without a password, homes behind a proxy, `OPENTODO_BASE_URL` or `OTF_OPENTODO_LINK` for a link phones can open), `CHANGELOG.md`.
