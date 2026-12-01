# Password validation feedback

## Problem

Pasting a password that fails the existing rules leaves the text in the field and keeps the action button disabled. The UI does not say why.

## Rules that stay the same

- Character set stays the current set: letters, numbers, and the original special characters. Space and backslash stay disallowed.
- Length stays 4–16 characters.
- A typed illegal character or a 17th typed character is still dropped.
- Paste, drop, and autofill still keep the full value.
- Button enable and disable logic does not change.

## Feedback

Show a red message under the password input, using the same red as `.pin-err`. Put the existing `.wrong` red border on that input.

Keep the static requirements sentence on the create-password and change-password pages.

Empty field: no message and no red border.

Non-empty field that fails the rules: show the first problem, in this order:

1. Character not allowed.
2. Longer than 16.
3. Shorter than 4.

On create-password and change-password, if the new password and the retype are both non-empty, each passes the rules, and they differ, show "Passwords do not match." under the retype field only.

## Copy

- "Password must be at least 4 characters."
- "Password must be at most 16 characters."
- "Password contains a character that isn't allowed."
- "Passwords do not match."

## Screens

- Create password: `.pin.new` and `.pin2.new`
- Change password: `.pin.old2.first`, `.pin.old2.second`, `.pin.old2.third`
- Unlock map: `.pin.entry`
- Lock box: `.lock-pin`

The existing `.pin-err` text "Password is incorrect." stays for a wrong saved password. It is separate from these format messages.

## Out of scope

- Changing the character set or the length limits.
- Changing when a button becomes enabled.
- A password field on the access-map page. That page has no password input.
