<p align="center">
  <img src="assets/app-icon.png" width="112" alt="lowkey app icon: a violet key">
</p>

<h1 align="center">lowkey</h1>

<p align="center"><b>Social, on your terms.</b><br>
A privacy-first app for spontaneous plans with friends.</p>

---

lowkey is an iPhone app for getting together: make a plan, invite your friends, talk it through,
share photos, and find public events nearby. Everything private is **end-to-end encrypted**. The
server stores and forwards data it cannot read, and it is designed to learn as little as possible
about who you are, who your friends are, and where you go.

I'm building it alone, from design to backend. It is in a private beta on TestFlight.

> The source code is private for now. This page describes the project and how it protects people.

## What you can do

- **Private events and groups.** Create a plan, invite people with a one-time link, chat, reply,
  react, pin messages and share photos. Change the group key when someone leaves.
- **Friends you meet in person.** You add a friend by scanning their QR code, face to face. There is
  no username to search for and no contact upload.
- **A profile wall.** Photos, texts and a drawn avatar, visible only to your friends.
- **Public events.** Bars and organizers publish signed events. You find them on a map "around you",
  join an open chat, and see which of your friends are going, without strangers or the server
  knowing who they are.
- **Recovery without an account.** A 12-word code restores your identity, friends and groups on a
  new phone. There is no email, no phone number and no password.
- **Safety tools.** You can block someone, mute a conversation, let an organizer hide a message, and
  report abuse with a proof that the author really wrote it. Lowkey's reviewer can remove a public
  event, refuse an organizer, send a sealed warning only its recipient can open, or ban a key
  through a signed list that every app checks.

## How it protects you

| Idea | What it means |
|---|---|
| **Everything private is a group** | An event, a group chat, a friendship and your wall are all groups with their own key. One mechanism, reviewed once. |
| **Keys stay on the phone** | Your identity is a key pair made on your phone, in the iOS Keychain. The local database is encrypted (SQLCipher). |
| **The server cannot read** | Messages, photos, event details and backups are encrypted before they leave the phone. |
| **The server does not know who speaks** | Members prove they belong to a group with a key shared by the group, so the server sees "a member", not which one. Messages are signed by their author *inside* the encryption. |
| **Removing someone really removes them** | Changing the key (rotation) gives the new key only to the people who stay. |
| **Files leak less** | Photos are padded to fixed sizes and their location data is removed. |
| **Location stays coarse** | Searching for events sends a ~5 km area, never your position. Distances are computed on the phone. |
| **Reports without accounts** | A report is sealed for the reviewer only, sent without a session, and kept for one year at most. |

**Cryptography:** libsodium only (X25519, Ed25519, XChaCha20-Poly1305, BLAKE2b, Argon2id for the
backup, sealed boxes), with domain-separated signatures and test vectors shared by the app and the
server. No home-made primitives.

**Honest limits.** The server still sees IP addresses and request timing, which could link groups
used by the same phone. Searching for events reveals a coarse area. Notifications are designed but
not built yet. Each release goes through an internal security review (the latest on 2 December
2026: dependencies, forged requests, the review tool); an independent review is planned before any
public launch.

## What's next

- **An anonymous channel:** an Oblivious HTTP relay run by a third party, so the server no longer
  sees IP addresses.
- **Searching without saying where:** choosing a place instead of your position, then one download
  per country so the server only learns the country; private information retrieval later.
- **Private notifications:** the push service learns only that something happened, not who wrote.

## Built with

| Part | Stack |
|---|---|
| iPhone app | React Native, Expo (SDK 57), TypeScript, expo-router, react-native-libsodium, SQLCipher |
| Server | Spring Boot 4, Java 17, PostgreSQL |
| Hosting | Microsoft Azure, Switzerland North (Container Apps, PostgreSQL, Blob Storage) |
| Quality | 240+ automated tests on the app, 260+ on the server, shared crypto test vectors |

lowkey started from *Spontaneo*, a group project in the Software Engineering Lab at the University
of Zurich, and has since been rebuilt around end-to-end encryption.

## Contact

Gabriel Vuattoux · [github.com/GabrielVuattoux](https://github.com/GabrielVuattoux)
