# Privacy Policy for PKHOOD SMP Bot

Last updated: August 7, 2026

This Privacy Policy explains how PKHOOD SMP Bot ("the Bot"), operated for PKHOOD, accesses, processes, stores, and uses information obtained through Discord and the associated Minecraft server.

## 1. Information We Process

The Bot may process the following information as necessary to provide its Minecraft and Discord integration features:

- Discord user IDs.
- Minecraft account UUIDs and usernames.
- Discord server membership information.
- Discord roles associated with server members.
- Message content sent in Discord channels specifically configured for the Discord-to-Minecraft chat bridge.

The Bot persistently stores the association between a Discord user ID and a Minecraft UUID when a user links their Discord and Minecraft accounts.

Discord server membership and role information may be accessed as needed for account-linking, membership verification, and role/group synchronization, but is not intentionally stored persistently outside Discord.

## 2. Message Content

The Bot uses Discord message content only to provide the configured Discord-to-Minecraft chat bridge.

When a message is sent in a Discord channel configured for Minecraft chat bridging, the Bot processes the message so that it can be displayed to players on the Minecraft server.

The Bot does not intentionally store Discord message content off-platform. Message content is not used for advertising, profiling, analytics, or machine-learning or artificial-intelligence model training.

## 3. How We Use Information

Information processed by the Bot is used only as necessary to provide its Discord and Minecraft integration features, including:

- Linking a Minecraft account with a Discord account.
- Determining whether a Minecraft account is linked.
- Verifying Discord server membership when required.
- Reading applicable Discord roles for configured role synchronization.
- Assigning configured roles to linked users.
- Synchronizing configured Discord roles and Minecraft permission groups.
- Relaying messages between configured Discord channels and Minecraft chat.
- Enforcing server features that require a linked Discord account.

We do not sell, license, rent, or use Discord API data for advertising or user profiling.

## 4. Data Storage and Security

Persistent Discord account-link information is stored in a managed MySQL database hosted by Aiven.

The stored account-link information consists primarily of the association between a Discord user ID and a Minecraft UUID.

Database data is encrypted at rest by the database hosting provider. Connections between the Minecraft server and the database use encrypted TLS connections.

Reasonable administrative and technical safeguards are used to restrict access to stored data to people and systems that require access to operate the Bot.

No security system can guarantee absolute security, but reasonable measures are maintained to protect stored information from unauthorized access, alteration, disclosure, or destruction.

## 5. Service Providers

Third-party infrastructure providers may process information only as necessary to provide hosting and infrastructure used by the Bot.

These providers include:

- Aiven, which provides the managed MySQL database used for persistent account-link storage.
- The Minecraft server hosting provider, which provides the infrastructure on which the Minecraft server and Bot operate.
- Discord, which provides the Discord platform and API through which Discord information is accessed.

Discord API data is not shared with advertising networks, data brokers, or other parties for commercial profiling purposes.

Information may also be disclosed when required by applicable law.

## 6. Data Retention

Discord user ID and Minecraft UUID account-link associations are retained for as long as the accounts remain linked and the information is necessary to provide the Bot's account-linking functionality.

The account-link association is deleted when the user unlinks their account or submits a valid deletion request.

Discord message content used by the chat bridge is processed transiently and is not intentionally retained by the Bot off-platform.

If operation of the Bot is permanently discontinued, stored Discord API data that is no longer required will be deleted.

## 7. Account Unlinking and Data Deletion

Users may remove their stored Discord-to-Minecraft account association by using:

`/discordsrv unlink`

on the Minecraft server.

Users who cannot access the Minecraft server may contact the server administration team through the community's Discord server and request deletion of their linked-account data.

A deletion request should identify the relevant Discord account and Minecraft account sufficiently for the administrators to locate the association.

Upon a valid deletion request, the stored Discord user ID to Minecraft UUID association will be removed.

Users may also contact the server administration team to ask questions about information associated with their linked account.

## 8. Children's Privacy

The Bot is not directed to anyone who is below the minimum age permitted to use Discord under Discord's Terms of Service or applicable law.

## 9. Changes to This Policy

This Privacy Policy may be updated if the Bot's functionality, data practices, hosting arrangements, or applicable requirements change.

When material changes are made, the "Last updated" date at the top of this policy will be revised.

Continued use of the Bot after an updated policy becomes effective is subject to the updated policy.

## 10. Contact

For privacy questions, data deletion requests, or concerns regarding the Bot, contact the server administration team through the official Discord server for PKHOOD.

This Bot is an independent integration using Discord's API and is not affiliated with or endorsed by Discord Inc.