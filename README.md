# لمّة على الويب — Lamma Web

A WhatsApp-style chat for a group of friends, running in the browser. Arabic first with full right-to-left layout, English second. This repository is the web side of Lamma; the Android app is a separate repository built from the same Flutter code.

Live site: https://lamma-chat-3ny.pages.dev

Sign-up is a phone number and a display name plus a password of six characters or more. There are no published demo accounts. The number is stored in international form but it is **not verified by SMS**: SMS costs money and this project runs on free tiers only. The same sentence is on the About screen.

![chat](screenshots/chat.png)

## What it does

- Accounts, direct chats, groups, realtime send and receive, read receipts, typing indicator, last seen, search inside a chat, pin, mute, archive.
- An offline queue for text: a message typed while the connection is down is retried until the server accepts it. It lives in memory only, so closing the tab loses it.
- Voice notes, photos, videos and files up to 25 MB, stickers and emoji, reply, reactions, forward, delete for me and delete for everyone, profile picture, status.
- Eight games played inside the conversation (below).
- Group admin roles and closed groups (below).

## The eight games

Open the games button next to the message box, pick a game, and both people play in the same conversation. Every move is a row in `game_moves` with a small jsonb payload, and the shared state lives in the `games` row, so a game does not need both phones awake at the same moment.

| Game | How a round goes |
| --- | --- |
| حجرة ورقة مقص | both pick at the same time; the round line names who won it |
| لعبة الذاكرة | sixteen face-down cards, two flips a turn, a matching pair scores and stays open |
| إكس أو | three by three, three in a row wins |
| خمن الكلمة | one person picks a word, the other guesses letter by letter on an Arabic keyboard; six wrong letters loses |
| تفضل إيه | both answer privately, then the card says whether you agreed |
| أسئلة وأجوبة | three questions, a point for each right answer, the right answer shown at the end of each |
| ارسم وخمن | one draws on a grid, the other guesses what it is |
| الكلمة الممنوعة | one picks three clue words out of eight, the other guesses the secret word from six; picking the trap word loses |

The three guessing games keep their answer out of the shared row. The answer lives in `game_secrets`, which only the player who set it can read, and a guess goes to the `game_guess` function on the server, which compares it and writes the new public state. The person guessing never receives the answer in their browser, only the result.

![game](screenshots/game-word.png)

## Group admin roles and closed groups

Three levels, enforced in the database, not only in the buttons:

- **Creator** (the person who made the group): can promote and demote admins, remove anyone, delete any message, close and reopen the group, rename it.
- **Admin**: can add ordinary members, remove ordinary members (never another admin or the creator), delete any message, close and reopen the group.
- **Member**: can read and send, leave, and delete their own message. No moderation powers.

The creator's own role cannot be changed and the group's creator cannot be reassigned. A closed group still shows its history but takes no new messages until the creator or an admin reopens it.

![admin roles](screenshots/admin-roles.png)
![closed group](screenshots/closed-group.png)

## Security notes

Row-level security is on for every table. In short:

- You can only read a conversation you belong to, and only write messages as yourself.
- `conversations.created_by`, `messages.sender_id` and a membership row's conversation and user cannot be changed by an update.
- Only the sender may change a message's text. An admin or the creator may only delete it for everyone, with an empty body and no media.
- Only the chat creator may add an admin or change a role.
- `game_secrets` is readable only by the player who set the answer, and a guess is checked by a server function.
- `game_guess` is not executable by anonymous visitors.
- Login and sign-up are throttled per client and per account.

The anon key in `lib/api.dart` is a public client key by design. The service key is never in this repository.

## Build and run

```
flutter pub get
flutter run -d chrome
flutter build web --release
```

`flutter build web --release` writes `build/web`, which is a plain static site: upload that folder to any static host. This project is hosted on Cloudflare Pages, and `web/_headers` sets the long cache headers for the hashed build files.

To use your own backend: create a free Supabase project, run `supabase/schema.sql` in its SQL editor, turn off email confirmation in Auth settings, then put your project URL and anon key in `lib/api.dart`.

## Tests

- `flutter test` runs 57 unit tests: phone-number normalisation, login email, the rules of all eight games (including that every word in the word bank can be typed on the letter board) and the Arabic and English strings.
- `python3 test/server_e2e.py` signs up three throw-away accounts and checks 25 rules against the real server: direct chat send and read, non-members cannot read or send, nobody can send as someone else, a three-member group where everyone sees everyone's messages, nobody can rewrite or move someone else's message, and storage folders that only members can use.
- `flutter analyze` reports no errors and no warnings.

## Diagrams

![architecture](docs/architecture.png)
![database](docs/erd.png)
![message flow](docs/flow.png)
![games](docs/games.png)

## Layout

```
lib/        app code (main.dart screens, api.dart server calls, game.dart, i18n.dart, theme.dart)
web/        index.html, manifest, icons, cache headers
supabase/   schema.sql, the whole database with its security rules
test/       unit tests and the server end-to-end check
docs/       diagrams (.dot sources and .png)
assets/     photos, fonts, stickers
screenshots/  the images used in this README
```

## Known limits

- The site is a Flutter web build, so the first load is a few megabytes of canvas renderer.
- No push notifications on the web; the tab has to be open.
- The offline queue keeps unsent text only while the tab stays open.

## Credits

Stickers are Google Noto Animated Emoji, licensed CC BY 4.0 (https://googlefonts.github.io/noto-emoji-animation/), resized to 160 px in `assets/stickers/`.
