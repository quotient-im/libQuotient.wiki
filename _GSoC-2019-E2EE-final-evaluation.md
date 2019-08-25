# Google Summer of Code 2019
# Matrix project final evaluation: libQuotient end-to-end encryption

**Name**: Alexey Andreyev

**e-mail**: yetanotherandreyev@gmail.com

**matrix**: [@aa13q:matrix.org](https://matrix.to/#/@aa13q:matrix.org)

**Idea**: ["Adding end-to-end encryption to more clients"](https://summerofcode.withgoogle.com/projects/#5821516577505280)

**Mentors**: [Alexey Rusakov](https://matrix.to/#/@kitsune:matrix.org), [Hubert Chathi](https://matrix.to/#/@uhoreg:matrix.org)

**Contribution**: [libQuotient GSoC E2EE PRs list](https://github.com/quotient-im/libQuotient/issues?q=author%3Aa-andreyev+label%3AGSoC2019)


## Progress details

- [x] Keys and room initialization tasks

[Provided PR](https://github.com/quotient-im/libQuotient/pull/329). To implement it, I've [added initial Qt<5.10 support to qtolm](https://gitlab.com/aa13q/libqtolm/commit/5bfc42417d8ee741d2f5a723a2939c895734b92b), [integrated qtolm to quotient](https://github.com/a-andreyev/libQuotient/commit/e081538272a292cc5982494120a6e8afbe7ccefd). Also provided [olm PR](https://gitlab.matrix.org/matrix-org/olm/commit/aa0c9ab6b51d182cb78ab4cc75c81c0054765bde), [libQtOlm MR](https://gitlab.com/b0/libqtolm/merge_requests/3) about in-tree dependencies building. Introduced `EncryptionManager` class to handle device-related encryption management and added initial support to save it via `AccountSettings::encryptionAccountPickle`. [Additional PR]() about new account and identity keys generation logic.

[The note from This Week In Matrix](https://matrix.org/blog/2019/06/21/this-week-in-matrix-2019-06-21)

- [x] Receiving encrypted messages

`TODO`

- [ ] Sending encrypted messages

Not emplemented yet. `TODO:` implementation details

- [ ] Managing devices list for users in the room

Not emplemented yet. `TODO:` implementation details

Additional contribution to test results with Quaternion: [aa13q-e2ee branch](https://github.com/quotient-im/Quaternion/commits/aa13q-e2ee)

## Video demonstration
[![Imgur](https://i.imgur.com/1TYQTEn.jpg)](https://youtu.be/gGykLh4mVDg)