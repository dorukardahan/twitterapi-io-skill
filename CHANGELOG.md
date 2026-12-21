# Changelog

## 3.8.35 - 2026-12-21

- **Final release.** TwitterAPI.io permanently shut down on December 19, 2026. The author will no longer maintain this skill or its read-only Hermes bundle.
- Both entry points now tell agents to stop before accessing credentials or calling the API. The endpoint references remain available for historical research.

## 3.8.34 — 2026-12-17

- Align active endpoint documentation with the live OpenAPI: 42 operations (35 GET, 7 writes; 8 overlapping webhook/stream operations).
- Remove 34 paths no longer present in the published spec from active lists; runtime availability is not inferred.

## 3.8.33

- Verify 76 active endpoints, required parameters, query/body placement, method counts and all curl examples against live OpenAPI and MCP docs.
- Companion MCP patches critical cross-spawn 7.0.6 to 7.1.2; npm-bundled development dependency audit findings remain.

## 3.8.32

- Verify all 76 active endpoints, required parameters, query/body placement, category counts, and 76 curl examples against live OpenAPI and companion MCP docs.
- Companion MCP patches Hono to 4.13.18 and @hono/node-server to 2.1.8; npm audit reports zero vulnerabilities.

## 3.8.31

- Document the live OpenAPI media-upload `processing_state` response and the 30–60 second wait for videos still processing on X.
- Verify 76 active endpoints, 221 request parameters, and 76 curl examples against the live OpenAPI; no endpoint or request parameter changes.

## 3.8.30

- Verify all 76 active endpoints, required parameters, query/body placement, category counts, and 76 curl examples against live OpenAPI and companion MCP docs.
- Companion MCP updates release-tooling npm to 11.21.2, patching bundled undici and ip-address. No high/critical audit findings remain; moderate npm-bundled glob/minimatch findings remain.

## 3.8.29

- Add GET /twitter/user/subscriptions with required userId, optional cursor, pagination, pricing, and curl examples in the full skill and Hermes read-only bundle.
- Sync coverage and counts to 76 active endpoints: 36 GET, 40 write, including 8 webhook/stream endpoints.

## 3.8.28

- Verify 75 active endpoints, 219 request parameters, method/category counts, and 75 curl examples against live OpenAPI and companion MCP docs.
- Companion MCP patches runtime @hono/node-server to 2.1.5; npm 11.21.1 development tooling still bundles vulnerable undici and ip-address pending an upstream npm 11 fix.

## 3.8.27

- Sync 23 action/media prices and the overview table with the live OpenAPI: 60 credits ($0.0006 per call), previously 200 or 300 credits.
- Companion MCP corrects the media-upload response field from `msg` to `message`.

## 3.8.26

- Add seven live V2 actions: unretweet, pin/unpin tweets, mute/unmute users, and block/unblock users, with required JSON bodies and curl examples.
- Sync coverage to 75 active endpoints: 35 GET, 40 write, including 8 webhook/stream endpoints.
- Refresh companion MCP runtime dependency security patches.

## 3.8.25

- security: companion MCP patches runtime `ip-address` to 10.7.4; development-only braces and npm-bundled ip-address findings remain.

- docs: correct the create-tweet V2 response example from `msg` to `message`, matching the live OpenAPI response schema.
- maintenance: verify all 68 active endpoints, 198 request parameters, category counts, and 68 curl examples.

## 3.8.24

- maintenance: verify all 68 active endpoints, 198 request parameters, method/category counts, and 68 curl examples against the live OpenAPI and MCP snapshot.
- security: companion MCP updates locked Hono from 4.13.8 to 4.13.13 for GHSA-5r4p-p66f-jhc7; the development-only braces advisory GHSA-vfj7-8cjw-p6xm remains unpatched upstream.

## 3.8.23

- docs: sync batch user pricing with the live OpenAPI: 1-99 returned users cost 18 credits each; 100+ cost 1 credit each ($0.01/1K), previously documented as 10 credits. Update both the full skill and Hermes read-only bundle.
- maintenance: verify 68 endpoints, 198 request parameters, category counts, and 68 curl examples; companion MCP tests pass 48/48. The development-only braces advisory GHSA-vfj7-8cjw-p6xm still has no patched release.

## 3.8.22

- maintenance: verify all 68 active endpoints, required parameters, query/body placement, method/category counts, and curl examples against live OpenAPI and MCP docs; no endpoint changes.
- maintenance: companion MCP release tooling updates npm 11.21.0 to 11.21.1 to resolve bundled dependency audit findings. The unpatched braces development-tooling advisory remains tracked in the MCP changelog.

## 3.8.21

- docs: align Login V2 response names with live OpenAPI (`login_cookies`, `status`, `message`) and remove the obsolete singular-response/plural-request distinction.

## 3.8.20

- docs: align tweet creation, DM, profile update, and community action pricing with the live OpenAPI (200 credits / $0.002); update Login V2 to 10,000 credits / $0.10 and preserve media pricing.

## 3.8.19

- docs: remove `quote_tweet_id` and `schedule_for` from the V2 create-tweet reference; neither field appears in the live OpenAPI request schema. The legacy create-tweet endpoint still supports `quote_tweet_id`.

## 3.8.18

- maintenance: verify all 68 active endpoints, required parameters, request locations, method/category counts, and curl-example coverage against the live OpenAPI and MCP documentation snapshot.

## 3.8.17

- docs: store the API key in the OS secret store (macOS Keychain, libsecret, or an owner-only file) instead of shell startup files, and add a one-line loader that sets `TWITTERAPI_IO_KEY` for a single shell without printing it.

## 3.8.16

- docs: align Login V2 TOTP guidance with the live OpenAPI: optional, strongly recommended base32 seed, not a fixed 16-character value or a 6-digit code.
- docs: clarify active legacy write paths and authentication exceptions for login, DM history, and `/oapi/` endpoints.

## 3.8.15

- maintenance: verify all 68 active endpoints, parameters, placements, category counts, and curl examples against the live OpenAPI; refresh the canonical ClawHub release.

## 3.8.14

- pricing: sync to live OpenAPI — follower/following endpoints now tiered (1-3 credits/item by page size, min 60 credits/call), follower IDs tiered (0.45-2 credits/ID by batch, min 100 credits/call), Login V2 trial price 300 -> 500 credits ($0.005). Updated SKILL.md pricing table, read/write references, and Hermes bundle.

## 3.8.13

- packaging: remove the cookie-based DM history endpoint from the Hermes bundled read reference and replace the bundled endpoint index with a public/API-key-only read index.

## 3.8.12

- docs: further clean the Hermes read-only bundle by removing login/write/proxy pricing, implementation notes, and error rows from `skills/twitterapi-io/SKILL.md`.

## 3.8.11

- packaging: make the Hermes bundle under `skills/twitterapi-io/` a read-only installable subset by excluding write/login/webhook mutation reference files that trigger community-skill safety blocking.
- docs: clarify that the bundled Hermes skill is for public read/search/timeline/replies/quotes/trends workflows, while the repository root keeps complete all-endpoints documentation for manual review.

## 3.8.10

- packaging: add a multi-file Hermes skill bundle under `skills/twitterapi-io/` so installs can include `references/*.md` instead of only the root `SKILL.md`.
- docs: add Hermes Agent install instructions for the bundled skill path and clarify that endpoint details are split across `SKILL.md` plus `references/`.

## 3.8.9

- fix: quote `metadata.updated` in `SKILL.md` so Hermes skill loading can JSON-serialize frontmatter metadata without treating the date as a YAML timestamp object.
- docs: add a generic agent safety default clarifying that Twitter/X workflows should remain read-only unless the user explicitly confirms a specific write/login/action operation.

## 3.8.8

- docs: document `displayTextRange` long-tweet pitfall in the Tweet object schema. On X Premium long tweets (text > 280 chars), the API delivers the full body in `text` but `displayTextRange[1]` still points to the abbreviated 280-char preview length — a naive `text[:displayTextRange[1]]` will chop the body. Added a Gotcha block with the safe rule (`len(text) <= 280`) and right/wrong Python snippet, plus an Edge Case note covering 281–320-char bodies where `displayTextRange` alone cannot distinguish short-tweet trailing URLs from short long-tweet bodies (resolve via `entities.urls` / `extendedEntities.media`). Codex P2 fix.

## 3.8.7

- fix: correct method-based endpoint counts in SKILL.md, README.md, and endpoint-index.md (35 GET / 33 write / 8 webhook-stream, with `/oapi/` overlap explained)

## 3.8.6

- fix: add live OpenAPI read endpoint `GET /twitter/user/followers_ids` and update counts to 68 total (32 read / 28 write / 8 webhook-stream)

## 3.8.5

- fix: remove duplicated `/oapi/x_user_stream/get_user_to_monitor_tweet` entry from read references so category coverage stays at 31 read / 28 write / 8 webhook-stream

## 3.8.4

- fix: sync create_tweet_v2 optional fields (`quote_tweet_id`, `schedule_for`) with live OpenAPI
- fix: correct send_dm_to_user attachment field to singular `media_id`
- fix: mark legacy upload_image `image_url` as required per live OpenAPI

## 3.8.3

- fix: rename write reference header to cover active legacy write/auth endpoints still present in live OpenAPI

## 3.8.2

- fix: move /oapi/my/info from read to webhook/stream category in endpoint-index and references

## 3.8.1

- fix: sync endpoint category counts to 67 active endpoints (31 read, 28 write, 8 webhook/stream)
- docs: add missing curl examples for legacy and bookmark endpoints

All notable changes to this skill will be documented in this file.

## [3.8.0] - 2026-04-10

### Added
- Added 9 active OpenAPI endpoints previously missing from the skill: `bookmark_tweet_v2`, `bookmarks_v2`, `unbookmark_tweet_v2`, `login_by_email_or_username`, `login_by_2fa`, `upload_image`, `create_tweet`, `like_tweet`, `retweet_tweet`

### Changed
- Total endpoint count: 58 → 67

## [3.7.2] - 2026-03-22

### Fixed
- Removed outdated "not in the official OpenAPI spec" notes from `tweet_timeline` and `tweets_timeline` — both are now in the live OpenAPI spec
- Updated endpoint-index.md header note: corrected total OpenAPI path count from 70 to 72

## [3.7.1] - 2026-03-21

### Fixed
- SKILL.md: read endpoint count corrected from 34 to 33
- Added missing curl example for `/oapi/my/info` in read-endpoints.md
- Added curl examples for `join_community_v2` and `leave_community_v2`
- `delete_rule`: `rule_id` marked as required (was incorrectly "optional")
- `spaces/detail`: `space_id` marked as required (was incorrectly "optional")
- `list/add_member` and `list/remove_member`: added note about V1 `auth_session` auth with no V2 alternative
- `remove_user_to_monitor_tweet`: added note about confusing `_to_` in path name
- `get_dm_history_by_user_id`: added credential exposure warning (login_cookies in GET query param)

## [3.7.0] - 2026-03-21

### Removed
- Removed all V3 endpoints (offline, confirmed by TwitterAPI.io team). V3 was taken down due to Twitter actively blocking third-party posting. Recommend official Twitter API for write-heavy use cases.

## [3.6.0] - 2026-03-20

### Changed
- Documentation refresh before the March 2026 write-path rollback.

## [3.5.3] - 2026-03-17

### Fixed
- `tweet/quotes`: added missing `sinceTime`, `untilTime`, `includeReplies` params (from OpenAPI spec)
- `user/search`: added missing `cursor` param
- `send_dm_to_user`: corrected body param from `receiver_id` to `user_id`, added `media_ids` and `reply_to_message_id` params
- `create_community_v2`: added missing required `description` param
- `delete_community_v2`: corrected to use `login_cookie` (singular) per OpenAPI, added missing `community_name` param
- `remove_user_to_monitor_tweet`: corrected body param from `x_user_name` to `id_for_user` (ID from get_user_to_monitor_tweet response)
- SKILL.md title version now matches frontmatter version

## [3.5.4] - 2026-03-17

### Fixed (audit-driven, 3 independent auditors: Opus + Codex + Kimi)
- REVERTED fabricated fix: `delete_community_v2` back to `login_cookies` (plural) — cron had incorrectly changed to `login_cookie` singular
- `list/followers` and `list/members`: param name `listId` → `list_id` (matches OpenAPI spec)
- `tweet/advanced_search`: `queryType` marked as required (was incorrectly shown as optional)
- `user/tweet_timeline`: `userId` marked as optional (was incorrectly shown as required)
- `user/search`: `query` marked as optional (per OpenAPI spec)
- `check_follow_relationship`: added params line, `target_user_name` marked as optional
- `spaces/detail`: added params line, `space_id` marked as optional
- `update_rule`: `is_effect` corrected to optional integer (0/1), was shown as required boolean
- `delete_rule`: `rule_id` corrected to optional

## [3.5.2] - 2026-03-17

### Fixed
- `update_avatar_v2` and `update_banner_v2`: corrected from JSON `image_url` to `multipart/form-data` binary `file` upload (matches OpenAPI spec)
- `update_profile_v2`: added missing `url` parameter, added char limits for all fields
- `update_profile_v2`: documented known backend bug (`output.buffer.transfer is not a function`) — twitterapi.io server-side issue, no client-side fix

## [3.5.1] - 2026-03-17

### Fixed
- Community read endpoints: corrected param name from `communityId` to `community_id` (matches OpenAPI spec) in all 5 community GET endpoints
- `get_tweets_from_all_community`: added missing required params `query` and `queryType` (was documented as cursor-only, but actually requires a search query)
- Endpoint index: added note about 6 V1 legacy endpoints still in OpenAPI (excluded from skill, deprecated in favor of V2)

## [3.5.0] - 2026-03-16

### Added
- `GET /twitter/list/tweets` endpoint — list tweets with sinceTime/untilTime filtering and includeReplies param (different from tweets_timeline)
- `GET /twitter/get_dm_history_by_user_id` endpoint — DM conversation history (requires login_cookies)
- `POST /twitter/list/add_member` endpoint — add member to list (uses auth_session/V1 auth, $0.001/call)
- `POST /twitter/list/remove_member` endpoint — remove member from list (uses auth_session/V1 auth, $0.001/call)

### Changed
- Total endpoint count: 54 → 58
- Read endpoints: 31 → 33, Write endpoints: 17 → 19

### Notes
- V1 legacy endpoints (create_tweet, like_tweet, retweet_tweet, login_by_email_or_username, login_by_2fa, upload_image) still present in OpenAPI but remain excluded (deprecated in favor of V2).

## [3.4.2] - 2026-03-16

### Fixed
- `get_user_timeline`: added missing `includeReplies` and `includeParentTweet` parameters (from OpenAPI spec)

## [3.4.1] - 2026-03-16

### Fixed
- `get_user_mentions`: corrected parameter from `userId` to `userName` (matches live API docs), added `sinceTime`/`untilTime` params, updated curl example
- `get_user_last_tweets`: added missing `includeReplies` (boolean) and `userId` (alternative) parameters
- `get_user_followers`: added missing `pageSize` (integer) parameter
- `get_user_followings`: added missing `pageSize` (integer) parameter
- SKILL.md common workflows: removed incorrect "mentions" from user ID lookup requirement (mentions uses userName directly)
- SKILL.md pricing table: added community info endpoint cost (20 credits)

## [3.4.0] - 2026-03-15

### Added
- `list_timeline` endpoint (GET /twitter/list/tweets_timeline)
- `get_user_timeline` endpoint (GET /twitter/user/tweet_timeline)

### Removed
- 6 deprecated V1 endpoints (create_tweet, like_tweet, retweet_tweet, login_by_email_or_username, login_by_2fa, upload_tweet_image)
- `get_dm_history_by_user_id` (removed from live API docs)
- `references/deprecated-v1.md` file
- V1 vs V2 comparison table from SKILL.md

### Changed
- Total endpoints: 59 → 54 (31 READ + 17 WRITE + 6 WEBHOOK/STREAM)
- Replaced V1/V2 comparison with single API version note

## [3.3.0] - 2026-03-08

### Added
- Platform advisory: Twitter search operator changes (since:/until: disabled)
- Workarounds: `since_time:UNIX` / `until_time:UNIX` format
- `within_time:Nh` relative time filter documentation

## [3.2.0] - 2026-02-21

### Changed
- Version bump to align with MCP server v1.0.22

## [3.1.0] - 2026-02-12

### Changed
- Comprehensive rewrite for LLM usability
- 4-model pipeline validation
- Live-scraped endpoint documentation

## [3.0.0] - 2026-02-12

### Changed
- Complete rewrite — new structure with references/ directory
- Split endpoints into read, write, webhook-stream categories
- Added pricing table, QPS limits, response schemas
