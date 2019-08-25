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
I've reused libQtOlm, which is a Qt wrapper to the matrix olm library and [contributed to provide better compatibility during its building and deployment](https://gitlab.com/b0/libqtolm/merge_requests?scope=all&utf8=%E2%9C%93&state=all&author_username=aa13q).
This also required to dive into the olm library itself and provide [minor patch](https://gitlab.matrix.org/matrix-org/olm/commit/aa0c9ab6b51d182cb78ab4cc75c81c0054765bde) for the olm CMake files too.


So, the basic structure of the project changed a bit, libQtOlm was added as a dependency to support libolm:

```
                              +--------------------------------------------+
                              |   Quaternion/Spectral/Telepathy|Tank/etc   |
+------------------+          +--------------------------------------------+
|      CS API      |  <---->  |                  libQuotient               |
+------------------+          +-------------------------------+------------+
|Synapse homeserver|          |               Qt              |  libQtOlm  |
+------------------+          +--------------------------------------------+
                                                              |   libolm   |
                                                              +------------+
```
During the coding period, I've resorted to [the specification](https://matrix.org/docs/spec/client_server/latest), [the guide](https://matrix.org/docs/guides/end-to-end-encryption-implementation-guide) and the [last year GSoC python implementation](https://github.com/Zil0/matrix-python-sdk/wiki) actively. And added [minor fix for the documentation](https://github.com/matrix-org/matrix-doc/pull/2157) about names constants at the documentation examples.

### Keys and room initialization tasks

After [sorting it out](https://github.com/quotient-im/libQuotient/commit/af623d68df8cec92277e9a40f18beac617b5d397) with the additional dependencies, I've focused on receiving `m.room.encryption` event properly to detect additional megolm properties such as rotation criteria: `rotation_period_msgs` and `rotation_period_ms`. After [the contribution](https://github.com/quotient-im/libQuotient/commit/bb98bd26bdd72998e09553e1703d552d1d217f86), I've got full `EncryptionEvent` support.

The next thing that [was introduced](https://github.com/quotient-im/libQuotient/commit/69ba71cca36b4a90328d169c845195f39c041a3a) is the `EncryptionManager` class, which provides methods to work with the olm account. `EncryptionManager` gives access to `QtOlm::Account` field from the QtOlm wrapper of the olm library. `EncryptionManager` was also implemented to handle all the device-specific initialization, such as handling `targetKeysNumber` and methods like uploading device and one-time keys, olm session decryption. To support saving olm account after application restarts, additional option `AccountSettings::encryptionAccountPickle` was introduced.

Next task was [uploading device keys](https://github.com/quotient-im/libQuotient/commit/79f6f33bbbd60eafe92b5187a3bf5fd8966f8bf5) and [one-time keys](https://github.com/quotient-im/libQuotient/commit/e1bee9d71d88d6500d2c6124689a0e8685aeab90) using `EncryptionManager`, which required attention to the request structure and fields. After that, it was possible to upload identity and one-time keys during successfull connection to the server. 

The result of the iteration was provided as [pull request](https://github.com/quotient-im/libQuotient/pull/329) for a review. Quotient and Spectral clients successfully uploaded device keys, while one-time keys required additional fixes during actual decryption later.

[The note at This Week In Matrix were also provided](https://matrix.org/blog/2019/06/21/this-week-in-matrix-2019-06-21).

### Receiving encrypted messages

Next step was to implement `EncryptedEvent` support. After the additional changes to the [libQtOlm](https://gitlab.com/b0/libqtolm/merge_requests?scope=all&utf8=%E2%9C%93&state=merged&author_username=aa13q) and [olm](https://gitlab.matrix.org/matrix-org/olm/commit/aa0c9ab6b51d182cb78ab4cc75c81c0054765bde) to support in-tree building, I've dived into the documentation to support encrypted messages, found minor issue at the example and fixed it at [the docs](https://github.com/matrix-org/matrix-doc/pull/2157) and [the library](https://gitlab.com/b0/libqtolm/merge_requests/3).

@kitsune provided recommendations on how to organize messages decryption on-the-go without storing them decrypted to avoid security and architecture problems. The `EncryptedEvent` event type is used when sending encrypted events. It can be used either within a room (in which case it will have all of the Room Event fields), or as a to-device event. The encrypted payload can contain any message event. However, for most of the cases, the message event is the room message event. And even for the to-device events, the context is for the room. So, to simplify integration to the timeline, `EncryptedEvent` is a `RoomEvent` inheritor. Strictly speaking though, it's not always a `RoomEvent`, but an `Event` in general. It's possible because `RoomEvent` interface is similar to `Event`'s one and doesn't add new restrictions, just provides additional features. This was also referenced at the code implementation.

The iteration with draft `EncryptedEvents` implementation was provided as a [PR](https://github.com/quotient-im/libQuotient/pull/335). @kitsune introduced new logging categories and fixed memory leaks and dangling pointers after that.

Looking at python implementation as a reference and implementing similar logic, I've started to realize better how the things work, how olm session is used to share the keys and initialize the megolm session at the room. And realized what parts are missing to implement receiving of the encrypted messages. 

During the debugging, I've fixed `EncryptionManager` initialization place, implemented `RoomKeyEvent` to support olm session initialization, added handling of the to-device messages and fixed megolm inbound session decryption logic. As a result, I've provided actual working code for receiving messages that could be reused at the project. I've also provided missing Arch Linux packages for the community to test it with my native environment too.

The result were introduced as final [PR](https://github.com/quotient-im/libQuotient/pull/346).

Additional contribution were provided to test results with Quaternion: [aa13q-e2ee branch](https://github.com/quotient-im/Quaternion/commits/aa13q-e2ee)

## Demonstration
[![Imgur](https://i.imgur.com/BKmhvni.jpg)](https://youtu.be/gGykLh4mVDg)

## Future work

Talking about future work, I'm going to sync it with the [libQuotient project board](https://github.com/quotient-im/libQuotient/projects). Next steps are:
- Managing devices list for users in the room
- Sending encrypted messages

While olm account management architecture and `device_one_time_keys_count` sync data handling is here, such tasks as session management after a restart and device verification still requires additional efforts. After that encrypted attachments support and key backups could also be added.

## Conclusion

To take part in the Google Summer of Code project was my dream. I'm very happy I've managed to took part this year, since it was the last year of my study, while I'm probably not very satisfied with my personal results.

From the beginning of the project, I've realized I'm very lucky since I've got all the chances to provide perfect results. [@Kaffeine](https://github.com/Kaffeine) helped me a lot with my TelepathyIM contribution. He helped me to evolve my CMake, git and Qt/C++ skills and that's how I've started contributing to the libQuotient before GSoC. After that, it turns out that I've accepted and received even two mentors. [@uhoreg](https://github.com/uhoreg) from the Matrix team, who helped me with End-to-End Encryption logic and olm/megolm understanding. And [@kitsune](https://github.com/KitsuneRal) from the Quotient project, who helped me a lot with the code review, with the architecture decisions and the library logic, and even with the time management (he was the one who watched carefully about my results). The last year GSoC python implementation and guide from [@Zil0](https://github.com/Zil0) were also here, and it turns out that Spectral developer [@BHat](https://github.com/encombhat) provided QtOlm wrapper right before GSoC stated. However, time management was my weak point, where I've made key mistakes, such as poor combination with my regular part-time job. I definitely should have reserved a small vacation at least for the final period of the project to handle tasks better. In the end, I've managed to debug the mistakes and provided encrypted messages receiving that could already be used at the clients. Also, I evolved my skills and dived into the megolm E2EE subject. I'm willing to continue my contribution to develop libQuotient as full-featured Qt-based Matrix library. 

In general, I am not disappointed. I'm wishing luck to all the future students who are reading this. I'm happy to receive support and contribute to an international open project not only for myself, but also for the other developers and users.