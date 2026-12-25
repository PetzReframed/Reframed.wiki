# Discord could hide later dates in an announcement

[Documentation](Home) | [Set-up and deployment](Setup) | [Game builds and Mods validation](Setup-Ci#changelog-on-discord)

The [publisher](https://github.com/PetzReframed/Reframed/blob/main/tools/shared/publish_changelog_discord.py)
could send several dates together with the same game link on each title.
[Discord displays only the first embed with a given URL in a message](https://docs.discord.com/developers/resources/message#embed-limits).
A confirmed message ID covers the whole payload, so the delivery history
could include entries that players could not see.

Each message now links only its first titled card. Later dates keep their
titles and descriptions. The [publisher tests](https://github.com/PetzReframed/Reframed/blob/main/tests/shared/test_publish_changelog_discord.py)
check multiple dates and the link on the next message.

This change affects future posts. Check earlier messages against their
receipts before correcting them. Clearing the delivery history would
resend entries that were already visible.
