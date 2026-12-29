## ADDED Requirements

### Requirement: Sign in by approving in OpenTodo

When the connected OpenTodo offers device sign-in, the sign-in screen SHALL offer "Sign in with OpenTodo" as its main
action. Starting it SHALL show a short code, to compare with the one OpenTodo shows, and a way to open OpenTodo, as a link
and as a QR code. The person SHALL be signed in here once they have approved in OpenTodo, without a password or a token
given here. However often a browser asks whether that has happened, one approval SHALL sign in one device. No token and no
secret of the sign-in SHALL reach the browser or the log.

#### Scenario: A member without a password
- **WHEN** Ari, whose OpenTodo account signs in with single sign-on, taps "Sign in with OpenTodo" on the phone, opens OpenTodo, signs in there and approves
- **THEN** the phone is in as Ari without anything typed or pasted here, and what Ari does is recorded in OpenTodo under Ari's name

#### Scenario: The kitchen tablet
- **WHEN** Sam starts it on the tablet, scans the QR code with a phone, finds the same code on both and approves there
- **THEN** the tablet is in as Sam, nothing was typed on it, and it is not a screen for the whole home until someone says so in Settings

#### Scenario: A link a phone can open
- **WHEN** this app reaches OpenTodo by a name that only the server knows, and is told where people open OpenTodo
- **THEN** the link and the QR code carry the address people open

#### Scenario: No address a phone can open
- **WHEN** this app reaches OpenTodo by a name that only the server knows, and neither side is told where people open OpenTodo
- **THEN** no code is shown, and the screen offers the password and the token

#### Scenario: The code to compare
- **WHEN** a sign-in was started
- **THEN** the screen shows the same code that OpenTodo's confirmation shows, in the largest letters on it, before OpenTodo is opened, beside the QR code and while it waits

#### Scenario: Back from OpenTodo
- **WHEN** Ari's phone closes the page while Ari is in OpenTodo, and Ari comes back before the time is over
- **THEN** the screen goes on waiting with the same code, or Ari is in when Ari has approved, and nothing has to be started again

#### Scenario: Two tabs
- **WHEN** two tabs of Ari's browser wait for the same sign-in and Ari approves
- **THEN** both are in as Ari, neither says that something went wrong, and Ari's devices list this browser once

#### Scenario: An answer that did not arrive
- **WHEN** the phone loses the network at the moment Ari is signed in, and asks again within a minute
- **THEN** the phone is in as Ari, and Ari's devices list it once

#### Scenario: Not approved
- **WHEN** the person cancels in OpenTodo
- **THEN** the screen says that it was not approved and offers to try again, and nobody is signed in

#### Scenario: Too late
- **WHEN** nobody approves within the time OpenTodo gives
- **THEN** the screen says that it took too long and offers to try again

#### Scenario: OpenTodo was restarted
- **WHEN** OpenTodo is restarted while a sign-in waits, and no longer knows it
- **THEN** the screen offers to try again with a new code, and nobody is signed in

#### Scenario: Someone from outside
- **WHEN** an OpenTodo user who is not in the home opens the link
- **THEN** OpenTodo lets them only cancel, the screen here says that it was not approved, and nothing about the home is shown to them

#### Scenario: Someone who left the home meanwhile
- **WHEN** a person approves and is taken out of the home before this app has the tokens
- **THEN** they are refused, nothing is stored, and the sign-in is ended in OpenTodo

#### Scenario: Only allowed to see
- **WHEN** the person lets OpenTodo give access only to see
- **THEN** it is refused, not stored and ended in OpenTodo, and the screen says that the home needs to change things too and offers to try again

#### Scenario: Not exactly the home
- **WHEN** what was approved reaches anything other than the home's workspace
- **THEN** it is refused with the reason, not stored, and ended in OpenTodo

#### Scenario: An OpenTodo without it
- **WHEN** the connected OpenTodo has no device sign-in
- **THEN** the sign-in screen is as before, with the password and the token

#### Scenario: An OpenTodo that gets it later
- **WHEN** OpenTodo starts after this app, or is updated to a version that has device sign-in while this app runs
- **THEN** the sign-in screen offers "Sign in with OpenTodo" within ten minutes, without a restart of this app

#### Scenario: The other ways stay
- **WHEN** the connected OpenTodo has device sign-in
- **THEN** the password and the pasted token are still offered, under "Another way"

#### Scenario: Waiting without having started
- **WHEN** a browser asks whether a sign-in is done without having started one, or for one that another browser started
- **THEN** it is refused and learns nothing about any sign-in

#### Scenario: OpenTodo does not answer
- **WHEN** OpenTodo cannot be reached while starting or waiting
- **THEN** the screen says that OpenTodo does not answer and to try again in a moment, and nobody is signed in

#### Scenario: Too many
- **WHEN** a sixth sign-in is started within a minute from one address, or twenty are waiting
- **THEN** it is refused with when to try again, without asking OpenTodo

#### Scenario: A link sent to someone of the home
- **WHEN** a stranger outside the home's network wants to start a sign-in to send its link to Ari, and the setting for outside is off
- **THEN** no sign-in is started and there is no link to send

#### Scenario: A second tap
- **WHEN** a person taps "Sign in with OpenTodo" twice
- **THEN** one sign-in is waiting and one code is shown

### Requirement: Starting it from outside the home

Starting "Sign in with OpenTodo" SHALL be possible from the home's network. From anywhere else it SHALL be possible only
when someone who may change the home's people has turned that on in Settings, on a device of their own, and it SHALL be off
at first.

#### Scenario: From outside, off
- **WHEN** someone outside the home's network opens the sign-in screen and the setting is off
- **THEN** the screen offers the password and the token only, and a request to start is refused

#### Scenario: From outside, on
- **WHEN** the setting is on
- **THEN** "Sign in with OpenTodo" works from anywhere the app can be opened

#### Scenario: Who may turn it on
- **WHEN** someone whose role may not change people, a shared screen or a helper's link tries to change the setting
- **THEN** it is refused and stays as it was

#### Scenario: Signed out
- **WHEN** someone who is not signed in asks for the setting to be changed
- **THEN** it is refused and stays as it was

### Requirement: Tokens that renew themselves

A sign-in made by approving in OpenTodo SHALL stay valid without the person doing anything, also for what the app does in
their name while no device of theirs has it open. An OpenTodo that does not answer SHALL sign nobody out. When OpenTodo no
longer accepts a sign-in, that person SHALL be asked to sign in again and others SHALL NOT be affected.

#### Scenario: The next morning
- **WHEN** Ari opens the app a day after signing in
- **THEN** Ari is still in and Today loads without a question

#### Scenario: Two things at once
- **WHEN** Ari's phone and the kitchen tablet, both in with Ari's sign-in, ask for something at the same moment after an hour of rest
- **THEN** both get their answer and Ari stays signed in

#### Scenario: A helper's link overnight
- **WHEN** a helper ticks a chore with the link Ari made, hours after Ari last opened the app
- **THEN** the tick is recorded in OpenTodo

#### Scenario: Mealie's plan overnight
- **WHEN** the home follows Mealie's meal plan, everyone signed in by approving in OpenTodo, and nobody opens the app for a day
- **THEN** a dish planned in Mealie that evening is in the home's plan the next morning

#### Scenario: A renewal whose answer is lost
- **WHEN** the network fails while a person's sign-in renews itself and OpenTodo has already answered
- **THEN** that person is asked to sign in again at the next request, everyone else stays in, and the sign-in from before is gone from that person's signed-in devices in OpenTodo

#### Scenario: OpenTodo is being updated
- **WHEN** OpenTodo does not answer for ten minutes, and sign-ins have to renew themselves in that time
- **THEN** the app says that OpenTodo does not answer, as it does today, and everyone is still in when OpenTodo is back

#### Scenario: OpenTodo has moved
- **WHEN** OpenTodo has been at another address since yesterday, and Ari, who signed in by approving, gives that address with the code from the server's log
- **THEN** the app uses the new address and nobody has to sign in again

#### Scenario: Another OpenTodo at the address
- **WHEN** the address Ari gives is that of another OpenTodo
- **THEN** the app says that this home is not there, keeps the address it had, and everyone stays in

#### Scenario: Ended in OpenTodo
- **WHEN** Ari ends "OpenTodo Family" among the signed-in devices in OpenTodo
- **THEN** Ari's devices here show the sign-in screen at their next request, and everyone else stays in

### Requirement: Signing out ends it in OpenTodo

When the app forgets a sign-in that was made by approving in OpenTodo, it SHALL end it in OpenTodo and forget its
tokens: when the person's last device here is signed out or was not used for 90 days, when the person is taken out of
the home, when another sign-in of theirs takes its place, and when the connection to OpenTodo is ended. It SHALL forget
it also when OpenTodo does not answer.

#### Scenario: The last device
- **WHEN** Ari signs out the only device Ari is in on
- **THEN** "OpenTodo Family" is gone from Ari's signed-in devices and from Ari's apps in OpenTodo

#### Scenario: One of two
- **WHEN** Ari signs out the phone and is still in on a computer
- **THEN** the computer stays in

#### Scenario: Not used for 90 days
- **WHEN** nobody has used a device of Ari's for 90 days
- **THEN** Ari is signed out here, and "OpenTodo Family" is gone from Ari's signed-in devices in OpenTodo

#### Scenario: Taken out of the home
- **WHEN** Sam is taken out of the home
- **THEN** Sam's devices here are signed out, and "OpenTodo Family" is gone from Sam's signed-in devices in OpenTodo

#### Scenario: Another sign-in
- **WHEN** Ari, who is in on the phone, signs in on a tablet too, by approving, with the password or with a token
- **THEN** the phone stays in, and the sign-in from before is gone from Ari's signed-in devices in OpenTodo

#### Scenario: A token from before
- **WHEN** Ari, who is in with a password or a pasted token, signs in by approving
- **THEN** all of Ari's devices here use the new sign-in, and the token from before stays in Ari's list of tokens in OpenTodo until Ari revokes it there

#### Scenario: After a lost answer
- **WHEN** Ari signs out on the last device after a renewal whose answer was lost
- **THEN** "OpenTodo Family" is gone from Ari's signed-in devices in OpenTodo all the same

#### Scenario: More than ten at once
- **WHEN** the connection is ended in a home where twelve people signed in by approving
- **THEN** everyone is signed out here at once, no token is left in this app's database, and a few minutes later "OpenTodo Family" is gone from the signed-in devices of all twelve

#### Scenario: Without a network
- **WHEN** OpenTodo cannot be reached while signing out
- **THEN** the device is signed out here all the same, and the app says that the sign-in may still be listed in OpenTodo
