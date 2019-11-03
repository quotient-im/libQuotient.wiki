# Introduction

The Quotient SDK strives to provide an efficient high-performance base for a wide range of Matrix clients, be they UI-less (bots) or with command-line or graphical user interface. The following classes form the foundation of the library:
* [`Connection`](https://github.com/quotient-im/libQuotient/blob/master/lib/connection.h#L108) - the entry point. Connects and logs in to the server, runs the sync loop, maintains the list of known rooms and users on a given homeserver.
* [`BaseJob`](https://github.com/quotient-im/libQuotient/blob/master/lib/jobs/basejob.h#L37) - the base for [handwritten](https://github.com/quotient-im/libQuotient/tree/master/lib/jobs) and [generated](https://github.com/quotient-im/libQuotient/tree/master/lib/csapi) classes to make network requests to a Matrix homeserver; `BaseJob` provides a means to check out the status of the request and load the results upon completion. All job classes need a `Connection` to actually run the request; typically they self-destruct upon (successful or unsuccessful) completion.
* [`Event`](https://github.com/quotient-im/libQuotient/blob/master/lib/events/event.h#L221) - the base class for all Matrix event types, standard or custom, known or unknown to Quotient. Events are usually received from the server but clients can create some of them in order to place a request to the homeserver. The system of events is extensible: clients can create new event types and, as long as they are defined correctly (see the section dedicated to events)
* [`Room`](https://github.com/quotient-im/libQuotient/blob/master/lib/room.h#L80) - encapsulates both the state and the timeline of a room (as seen through a given `Connection`) and provides operations to interact with it.
* [`User`](https://github.com/quotient-im/libQuotient/blob/master/lib/user.h#L31) - represents a Matrix user (as seen through a given `Connection`), maintains its display names and avatars. [`Connection::user()`](https://github.com/quotient-im/libQuotient/blob/master/lib/connection.h#L302) accessors return a somewhat special `User` object representing the user identified by the connection's access token (aka "local user").

Most of "job" (network request) classes are automatically generated from [Swagger (OpenAPI) files provided in matrix-doc repo](https://github.com/matrix-org/matrix-doc/tree/master/api/client-server) using [GTAD](https://github.com/KitsuneRal/gtad). See [the respective section of CONTRIBUTING.md](https://github.com/quotient-im/libQuotient/blob/master/CONTRIBUTING.md#generated-c-code-for-cs-api) for more details.

# Example of usage
TODO: turn it to a minimalistic Matrix client
```cpp
#include <connection.h>
#include <room.h>
#include <QCoreApplication>
#include <iostream>

void main(int argc, char* argv[]) {
    if (argc < 4)
        return -1;

    QCoreApplication app(argc, argv);
    const auto* userMxid = argv[1];
    const auto* password = argv[2];
    const auto* deviceName = argv[3];

    using Quotient::Connection;

    // You can create as many connections (to as many servers) as you need.
    // When logging in via mxid and password the connection gets a new access token.
    // Connection::connectWithToken() allows to connect using an existing access token.
    auto* c = new Connection(&app);
    c->connectToServer(userMxid, password, deviceName); // The homeserver is resolved from the user name
    connect(c, &Connection::connected, с, [c] {
        qInfo() << "Connected, server: " << c->homeserver().toDisplayString();
        c->syncLoop();
    });
    connect(c, &Connection::resolveError, c, [c](const QString& error) {
        qInfo() << "Failed to resolve the server: " << error;
        app.exit(-2);
    });
    // connectSingleShot() is Qt's connect() that triggers exactly once and then disconnects
    Quotient::connectSingleShot(c, &Connection::syncDone, c, [c] {
        const auto& allRooms = c->allRooms();
        qInfo() << "Sync done;" << allRooms.count() << "room(s) and"
                << c->users().count() << "user(s) received";
        for (auto* room: allRooms) {
            qInfo() << "\nRoom display name:" << room->displayName()
                    << "\nRoom topic:" << room->topic()
                    << "\nJoined members:" << room->joinedCount() << "\n";
        }
        qInfo() << "That's all, thank you";
        c->logout();
    });
    connect(c, &Connection::loggedOut, &app, &QCoreApplication::quit);

    return app.exec(); // Start event loop through which things actually happen
}
```

# Connection
TODO

# Jobs
TODO

# Events
TODO

# Room
TODO

# User
TODO
