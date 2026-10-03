> **Status:** draft  
> **Audience:** KeePassDX maintainers now; users later  
> **Last verified:** 2026-10-03  
> **Issues:** fork [#2](https://github.com/cprima-forks/KeePassDX/issues/2), fork [#8](https://github.com/cprima-forks/KeePassDX/issues/8)

# Phone links in KeePassDX

KeePassDX should make stored contact information useful at the moment it is needed, without
making the password manager responsible for communication itself.

## The vision

A person can store a phone number in a KeePassDX entry and use it immediately from the entry.
When the number is shown as a link, one tap hands it to Android's appropriate phone handler. The
person remains in control: KeePassDX never places a call, and the receiving application still
requires the person's confirmation.

The stored entry remains ordinary KeePass data. Viewing a number may make it actionable, but it
does not change the value, create a contact, or introduce a new field type.

## Why this matters

People keep contact details alongside the credentials, services, and identities they belong to.
They should not have to copy a number into another application or maintain a duplicate contact
just to use it. A small, predictable interaction can connect stored information to the action it
describes while preserving the local, private character of KeePassDX.

## Design principles

### Useful at the point of use

An entry should expose an appropriate action when its value clearly represents one. The action
must remain understandable and reversible; displaying a link is not the same as performing the
action.

### The user stays in control

KeePassDX hands values to Android and lets the receiving application ask for confirmation. It does
not place calls, send messages, or silently invoke an external service.

### Stored data stays untouched

Link presentation is a property of viewing an entry. It must never rewrite, normalize, or remove
anything from the value that the user stores, edits, copies, or exports.

### Standards provide the common language

Phone-link behavior starts with the `tel:` URI scheme and RFC 3966. Standards define the basis for
interpretation; explicit product decisions define where KeePassDX chooses to be narrower or more
permissive. [Research-RFC-3966](Research-RFC-3966) and [Research-E123](Research-E123) record the
background for the supported and possible future notations.

### Conservative recognition

KeePassDX should link only values that are unambiguously intended as phone links. It should avoid
turning ordinary prose, embedded web addresses, protected values, or unrelated fields into
actions. When recognition is uncertain, plain text is the safer result.

### Small, explainable extensions

Optional or staged behavior may be controlled by a documented feature flag. Extensions should be
introduced only when their behavior can be explained to users and tested across the environments
that receive the value.

## Scope

The initial vision is deliberately narrow:

- explicit `tel:` values in the URL field;
- local numbers and the RFC 3966 parameters `ext`, `isub` and `phone-context`;
- a link that represents the phone value, not a change to the stored entry;
- hand-off to Android's phone handler, with no call placed by KeePassDX;
- ordinary web and e-mail links continuing to work as before;
- no network service, contact synchronization, or new permission required.

Other fields and other schemes such as `sms:`, `callto:`, and `sip:` may be considered separately.
Numbers written in E.123-style groups are a possible extension;
they are not implied by this vision's initial scope. Any such extension must preserve the same
privacy, control, and conservative-recognition principles.

## What success looks like

The feature feels unsurprising: a user recognizes the value, taps it, sees the expected Android
phone interface, and decides whether to continue. The database remains unchanged, unrelated text
is not made actionable, and the behavior is clear enough to document, test, and maintain without
turning KeePassDX into a dialer.

The detailed target behavior belongs in [Expected behaviour](Expected-Behaviour-Tel-Links). The
vision explains why the feature exists and the qualities it must preserve; the detailed behavior
and test pages explain how those qualities are checked.
