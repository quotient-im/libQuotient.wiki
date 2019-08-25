# Google Summer of Code 2019
# Matrix project final evaluation: end-to-end encryption

**libQMatrixClient was [renamed](https://github.com/quotient-im/libQuotient/issues/325) to libQuotient*

**Name**: Alexey Andreyev

**E-mail**: yetanotherandreyev@gmail.com

**Matrix**: [@aa13q:matrix.org](https://matrix.to/#/@aa13q:matrix.org)

**Idea**: [Adding end-to-end encryption to more clients](https://summerofcode.withgoogle.com/projects/#5821516577505280)

**GSoC project page**: [link](https://summerofcode.withgoogle.com/organizations/6624344617254912/#5821516577505280)

**Mentors**: [Alexey Rusakov](https://matrix.to/#/@kitsune:matrix.org), [Hubert Chathi](https://matrix.to/#/@uhoreg:matrix.org)

**Contribution**: [libQuotient GSoC E2EE PRs list](https://github.com/quotient-im/libQuotient/issues?q=author%3Aa-andreyev+label%3AGSoC2019)


## The work done

The project aimed at adding end-to-end encryption to libQuotient for future support in Qt/libQuotient-based client like [Quaternion](https://matrix.org/docs/projects/client/quaternion) and [Spectal](https://matrix.org/docs/projects/client/spectral), or even [Telepathy IM](https://github.com/TelepathyIM/telepathy-tank).

Regarding my initial [proposal](https://github.com/quotient-im/libQuotient/wiki/_GSoC-2019-E2EE-proposal), I’ve completed tasks enough for message receiving, and not finished tasks related to message sending.

Focused on libQuotient, I've also [added changes to Quaternion client](https://github.com/quotient-im/Quaternion/commits/aa13q-e2ee) to support the proposed API and test the results.
I've reused libQtOlm, which is a Qt wrapper to the matrix olm library and [contributed to provide better compabitily during building and deployment](https://gitlab.com/b0/libqtolm/merge_requests?scope=all&utf8=%E2%9C%93&state=all&author_username=aa13q).
This also required to dive into the olm library itself and provide [minor patch](https://gitlab.matrix.org/matrix-org/olm/commit/aa0c9ab6b51d182cb78ab4cc75c81c0054765bde) for the olm CMake files too.


So, the basic structure of the project changed a bit, libQtOlm was added as dependency:

```
                              +--------------------------------------------+
                              |   Quaternion/Spectral/Telepathy-Tank/etc   |
+------------------+          +--------------------------------------------+
|      CS API      |  <---->  |                  libQuotient               |
+------------------+          +-------------------------------+------------+
|Synapse homeserver|          |                               |  libQtOlm  |
+------------------+          +-------------------------------+------------+
                              |                     Qt                     |
                              +-------------------------------+------------+
                              |                               |   libolm   |
                              +-------------------------------+------------+
```
During the coding period, I've resorted to [the specification](https://matrix.org/docs/spec/client_server/latest), [the guide](https://matrix.org/docs/guides/end-to-end-encryption-implementation-guide) and the [python last year GSoC implementation](https://github.com/Zil0/matrix-python-sdk/wiki) actively. And added [minor fix for the documentation](https://github.com/matrix-org/matrix-doc/pull/2157) about names constants at the documentation examples.

### Keys and room initialization tasks

`TODO` more details

[Provided PR](https://github.com/quotient-im/libQuotient/pull/329). To implement it, I've [added initial Qt<5.10 support to qtolm](https://gitlab.com/aa13q/libqtolm/commit/5bfc42417d8ee741d2f5a723a2939c895734b92b), [integrated qtolm to quotient](https://github.com/a-andreyev/libQuotient/commit/e081538272a292cc5982494120a6e8afbe7ccefd). Also provided [olm PR](https://gitlab.matrix.org/matrix-org/olm/commit/aa0c9ab6b51d182cb78ab4cc75c81c0054765bde), [libQtOlm MR](https://gitlab.com/b0/libqtolm/merge_requests/3) about in-tree dependencies building. Introduced `EncryptionManager` class to handle device-related encryption management and added initial support to save it via `AccountSettings::encryptionAccountPickle`. [Additional PR]() about new account and identity keys generation logic.

[The note from This Week In Matrix](https://matrix.org/blog/2019/06/21/this-week-in-matrix-2019-06-21)

### Receiving encrypted messages

`TODO` more details

Additional contribution to test results with Quaternion: [aa13q-e2ee branch](https://github.com/quotient-im/Quaternion/commits/aa13q-e2ee)

## Demonstration
[![Imgur](https://i.imgur.com/BKmhvni.jpg)](https://youtu.be/gGykLh4mVDg)

## Future work
`TODO` more details

- [ ] Sending encrypted messages
- [ ] Managing devices list for users in the room

## Conclusion

`TODO`