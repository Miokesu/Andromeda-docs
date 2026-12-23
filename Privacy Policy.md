# Andromeda Discord Bot - Privacy Policy

1. Data Collection and Processing
Andromeda collects and processes only the minimum data required for its configured features:
- Discord server IDs, channel IDs, role IDs, and user IDs used for server settings, whitelists, moderation cases, reports, cross-server ban appeals, and staff Leave of Absence (LOA) records (stored in SQLite via aiosqlite).
- Server-configured automod rules, prohibited word lists, and 64-bit difference hashes (dHash) of known scam images (no raw scam image files are stored on disk).
- Message content and attachment metadata processed in real time only on servers where administrators enable `/automod` or `/logging`. For deletion logging, incoming image attachments are held briefly in an in-memory TTL cache (up to 10 minutes) and are never written to disk.
- Member join, leave, and update events (roles, nicknames, and timeouts) processed only on servers where administrators enable member logging via `/logging`.

2. Use of Data
Collected data is used solely to provide Andromeda's administration, moderation, custom automod, configurable event logging, permission management, reporting, appeals, and LOA features. Message content is never used to train machine learning or AI models.

3. Third-Party Disclosure
We do not sell, trade, rent, or otherwise share collected user or server data with third parties or external services. Data is stored within the bot's hosting environment.

4. Data Retention and Deletion
Configuration and moderation records are kept only while needed for server administration. Users and server administrators can request removal of their stored data by contacting the developer via miokesu / 1111790955088072810 or Support Server - https://discord.gg/VYNSuVzDUR. If the Bot is removed from a server, data related to that server may be permanently deleted within 30 days.

