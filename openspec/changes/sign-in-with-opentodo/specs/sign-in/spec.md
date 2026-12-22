## ADDED Requirements

### Requirement: Sign in by approving in OpenTodo

When the connected OpenTodo offers device sign-in, the sign-in screen SHALL offer "Sign in with OpenTodo" as its main
action. Starting it SHALL show a short code and a way to open OpenTodo, as a link and as a QR code. The person SHALL be
signed in here once they have approved in OpenTodo, without a password or a token given here. No token and no secret of
the sign-in SHALL reach the browser or the log.

#### Scenario: A member without a password
- **WHEN** Ari, whose OpenTodo account signs in with single sign-on, taps "Sign in with OpenTodo" on the phone, opens OpenTodo, signs in there and approves
- **THEN** the phone is in as Ari without anything typed or pasted here, and what Ari does is recorded in OpenTodo under Ari's name

#### Scenario: The kitchen tablet
- **WHEN** Sam starts it on the tablet, scans the QR code with a phone and approves there
- **THEN** the tablet is in as Sam, nothing was typed on it, and it is not a screen for the whole home until someone says so in Settings

#### Scenario: A link a phone can open
- **WHEN** this app reaches OpenTodo by a name that only the server knows, and is told where people open OpenTodo
- **THEN** the link and the QR code carry the address people open

#### Scenario: No address a phone can open
- **WHEN** this app reaches OpenTodo by a name that only the server knows, and neither side is told where people open OpenTodo
- **THEN** no code is shown, and the screen offers the password and the token

#### Scenario: The code to compare
- **WHEN** a sign-in was started
- **THEN** the screen shows the same code that OpenTodo's confirmation shows, as the largest thing on it, before OpenTodo is opened and while it waits

#### Scenario: Not approved
- **WHEN** the person cancels in OpenTodo
- **THEN** the screen says that it was not approved and offers to try again, and nobody is signed in

#### Scenario: Too late
- **WHEN** nobody approves within the time OpenTodo gives
- **THEN** the screen says that it took too long and offers to try again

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
when someone who may change the connection has turned that on in Settings, and it SHALL be off at first.

#### Scenario: From outside, off
- **WHEN** someone outside the home's network opens the sign-in screen and the setting is off
- **THEN** the screen offers the password and the token only, and a request to start is refused

#### Scenario: From outside, on
- **WHEN** the setting is on
- **THEN** "Sign in with OpenTodo" works from anywhere the app can be opened

#### Scenario: Who may turn it on
- **WHEN** someone who may not change the connection, or a shared screen, tries to change the setting
- **THEN** it is refused

### Requirement: Tokens that renew themselves

A sign-in made by approving in OpenTodo SHALL stay valid without the person doing anything, also for what the app does in
their name while no device of theirs has it open. When OpenTodo no longer accepts it, the person SHALL be asked to sign
in again and others SHALL NOT be affected.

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
- **THEN** that person is asked to sign in again at the next request, and everyone else stays in

#### Scenario: Ended in OpenTodo
- **WHEN** Ari ends "OpenTodoFamily" among the signed-in devices in OpenTodo
- **THEN** Ari's devices here show the sign-in screen at their next request, and everyone else stays in

### Requirement: Signing out ends it in OpenTodo

When a person's last device here is signed out, or the connection to OpenTodo is ended, the app SHALL end that person's
sign-in in OpenTodo and forget its tokens.

#### Scenario: The last device
- **WHEN** Ari signs out the only device Ari is in on
- **THEN** "OpenTodoFamily" is gone from Ari's signed-in devices in OpenTodo

#### Scenario: One of two
- **WHEN** Ari signs out the phone and is still in on a computer
- **THEN** the computer stays in

#### Scenario: Without a network
- **WHEN** OpenTodo cannot be reached while signing out
- **THEN** the device is signed out here all the same, and the app says that the sign-in may still be listed in OpenTodo
