# Changelog

All notable changes to rsg-stores. Newest first.

## 3.3.0

### New
- **The till is the society account.** With `Config.Society.SalesToSociety` (default `true`) every sale, buy-back, wholesale purchase, upkeep charge and till withdrawal of a store that has a society uses its rsg-society account instead of the `rsg_shops_npcs.balance` column. The owner sees the same money in the Manage Store panel and in the society menu.
- Money already in a store's database till is moved into its society account on the next start.
- Set `SalesToSociety = false` for a separate till. If rsg-society is stopped, stores fall back to the database till until it is back.
- Each sale shows as a `till [rsg-stores]` entry in the society ledger (cleaned up by rsg-society's `PruneDays`).

## 3.2.0

### New
- **rsg-society integration.** Every player-owned store now gets its own job (`store_<id>`) and a job society in rsg-society (treasury, members, ranks, storage, audit). The owner holds the boss grade; hired staff hold the first grade and are added and removed with the staff list. The job label follows the store name.
- Applies to stores opened with the shop sign, stores an admin creates or hands to a player, and (on the next start) stores that already exist.
- Closing a store (pack up, eviction, repossession, admin delete or clearing the owner) removes the society and job and pays the account balance to the owner when they are online. If the owner is offline the balance is forfeited and printed in the server console.
- New config `Config.Society` (`Enabled`, `JobPrefix`, `JobType`, `Grades`). Needs rsg-society 3.4.0 or newer; it is optional and a stopped rsg-society never blocks a store.
- New file `server/sv_society.lua`.

## 3.1.2

### Documentation
- `DOCS.md`: added a generated technical reference (dependencies, database, configuration, exports, callbacks, events, commands, items, locales) with code examples, read straight from the source.
