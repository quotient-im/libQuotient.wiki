## Developer notes: unread_count

In order to still keep around the information about unread messages without storing the local timeline in the cache, `Room::Private::unreadMessages` (exposed via `Room::unreadCount()`) is saved to the cache. Since the cache is saved on an existing or empty timeline but is always read into an empty timeline, one should be careful with the arising room state discrepancy. The possible cases are as follows:
0. Default: `unread_count == -2`: seeing this as output from any library call means a bug.
1. Local timeline empty when saving: restoring as is in all cases
    1. `unread_count == -1`: "all read"
    1. `unread_count >= 0`: "at least unread_count unread"
2. Local timeline non-empty when saving:
    1. Read marker outside the timeline:
        1. `unread_count == -1`: invalid case, should be corrected to `unread_count = 0`
        1. `unread_count >= 0`: "_at least_ `unread_count` unread" (even for 0), restores to state 1ii
    1. Read marker within the timeline:
        1. `unread_count == -1`: "all read", restores to state 1i
        1. `unread_count > 0`: "_exactly_ `unread_count` unread", restores to state 1ii
        1. `unread_count == 0`: invalid case, should be corrected to `unread_count = -1`