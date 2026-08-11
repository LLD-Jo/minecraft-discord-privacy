# Privacy Policy for PKHOOD SMP Bot

**Last updated: August 11, 2026**

This Privacy Policy explains how PKHOOD SMP Bot ("the Bot"), maintained for the PKHOOD community Minecraft server, accesses, processes, stores, and uses information obtained through Discord and the associated Minecraft server.

## 1. Information We Process

The Bot may process the following information as necessary to provide its Minecraft and Discord integration features:

* Discord user IDs.
* Discord usernames and display names where needed for account-linking or display purposes.
* Minecraft account UUIDs and usernames.
* Discord server membership information.
* Discord roles associated with server members.
* Message content sent in Discord channels specifically configured for the Discord-to-Minecraft chat bridge.
* Minecraft chat messages relayed through configured Minecraft-to-Discord chat channels.
* Temporary account-linking codes and related identifiers used to complete Discord-to-Minecraft account linking.

When a user links their Discord and Minecraft accounts, the Bot persistently stores the association between the Discord user ID and Minecraft UUID.

Discord server membership, role information, usernames, and display names may be accessed as needed for account linking, membership verification, role/group synchronization, and display purposes, but are not intentionally stored persistently in the Bot's account-link database unless required as part of the account-linking system.

## 2. Chat Message Content

The Bot processes message content only as necessary to provide the configured Minecraft and Discord chat bridge.

When a message is sent in a Discord channel configured for Minecraft chat bridging, the Bot reads and processes that message so it can be displayed to players on the Minecraft server.

Likewise, Minecraft chat messages sent through a configured bridged Minecraft channel may be transmitted to the corresponding Discord channel.

The Bot does not intentionally store bridged message content in its persistent account-link database.

Messages may remain available through Discord or through normal Minecraft server or service logs according to the operation and retention practices of those systems.

Message content is not used by the Bot for advertising, profiling, analytics, or machine-learning or artificial-intelligence model training.

## 3. How We Use Information

Information processed by the Bot is used only as necessary to provide its Discord and Minecraft integration features, including:

* Linking a Minecraft account with a Discord account.
* Generating and validating temporary account-linking codes.
* Determining whether a Minecraft account is linked.
* Verifying Discord server membership when required.
* Reading applicable Discord roles for configured role synchronization.
* Assigning configured Discord roles to linked users.
* Synchronizing configured Discord roles and Minecraft permission groups.
* Relaying messages between configured Discord channels and Minecraft chat.
* Enforcing Minecraft server features that require a linked Discord account.
* Displaying relevant Discord or Minecraft account information when using account-linking features.
* Operating and troubleshooting the integration.

We do not sell, license, rent, or use Discord API data for advertising, marketing profiles, or user profiling.

## 4. Data Storage and Security

Persistent Discord-to-Minecraft account-link information is stored in a managed **TiDB Cloud database provided by PingCAP**. TiDB is compatible with the MySQL protocol used by DiscordSRV.

The persistent account-link information primarily consists of the association between a Discord user ID and a Minecraft UUID.

Temporary account-linking codes and related information may also be stored while an account-linking request is pending. These codes are used only to complete the account-linking process and are not intended to be retained as permanent user records.

Discord usernames, display names, server membership information, roles, and bridged message content are not intentionally stored in the TiDB Cloud account-link database as persistent user records.

Database data is encrypted at rest by the database hosting provider. Connections between the Minecraft server and TiDB Cloud use encrypted TLS connections.

Reasonable administrative and technical safeguards are used to restrict access to stored data to people and systems that require access to operate, maintain, or troubleshoot the Bot.

No security system can guarantee absolute security, but reasonable measures are maintained to protect stored information from unauthorized access, alteration, disclosure, or destruction.

## 5. Service Providers

Third-party service and infrastructure providers may process information only as necessary to provide the services and infrastructure used by the Bot.

These providers include:

* **PingCAP / TiDB Cloud**, which provides the managed MySQL-compatible database used for persistent Discord-to-Minecraft account-link storage.
* **Nodecraft**, which provides the server infrastructure on which the Minecraft server and DiscordSRV Bot integration operate.
* **Discord**, which provides the Discord platform and API through which Discord information, messages, membership information, and roles are accessed and through which Bot messages are sent.

Infrastructure providers may themselves use underlying cloud infrastructure providers as part of delivering their services.

Discord API data is not shared with advertising networks, data brokers, or other parties for advertising or commercial profiling purposes.

Information may also be disclosed when required by applicable law or legal process.

## 6. Data Retention

Discord user ID and Minecraft UUID account-link associations are retained for as long as the accounts remain linked and the information remains necessary to provide the Bot's account-linking and linked-account functionality.

Temporary account-linking codes are retained only for as long as necessary to complete or expire the relevant linking attempt.

The stored Discord-to-Minecraft account association is removed when the account is unlinked or when a valid deletion request is processed.

Discord membership and role information is accessed as necessary for the Bot's functionality rather than intentionally retained as permanent records in the account-link database.

Bridged Discord message content is processed for message relay and is not intentionally retained in the Bot's TiDB Cloud account-link database.

If operation of the Bot is permanently discontinued, stored Discord API data that is no longer required will be deleted.

Data may also be deleted when retention is no longer necessary for the Bot's stated functionality or when deletion is otherwise required by Discord or applicable law.

## 7. Account Unlinking and Data Deletion

Users may remove their stored Discord-to-Minecraft account association by using the following command on the Minecraft server where that command is available:

`/discordsrv unlink`

Users may also contact the Minecraft server administration team through the official PKHOOD community Discord server and request deletion of their linked-account data.

This option may be used if the user cannot access the Minecraft server, cannot use the unlink command, or otherwise wants the administration team to process the request directly.

A deletion request should identify the relevant Discord account and Minecraft account sufficiently for the administrators to locate the stored association.

Upon a valid deletion request, the stored association between the user's Discord account and Minecraft account will be removed from the Bot's account-link database when it is no longer required for the Bot's functionality.

Users may also contact the server administration team to ask questions about information associated with their linked account or to request correction of inaccurate linked-account information.

## 8. Children's Privacy

The Bot is not directed to anyone who is below the minimum age permitted to use Discord under Discord's Terms of Service or applicable law.

Users must meet the age requirements applicable to their use of Discord and the PKHOOD community services.

## 9. Changes to This Policy

This Privacy Policy may be updated if the Bot's functionality, data practices, service providers, hosting arrangements, or applicable requirements change.

When material changes are made, the **Last updated** date at the top of this policy will be revised.

Continued use of the Bot after an updated policy becomes effective is subject to the updated policy.

## 10. Contact

For privacy questions, requests to correct or delete linked-account data, or other concerns regarding the Bot, contact the Minecraft server administration team through the official Discord server for PKHOOD.

PKHOOD SMP Bot is an independent integration using Discord's API and is not affiliated with or endorsed by Discord Inc.
