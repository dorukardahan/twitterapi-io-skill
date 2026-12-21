# Endpoint Index (42 archived endpoints)

> Historical reference only. TwitterAPI.io permanently shut down on December 19, 2026. Do not run these examples.

Note: OpenAPI spec contains 43 total paths. Excluded from this skill: 1 non-Twitter (`/plants`).
Counting by HTTP method from the archived OpenAPI: 35 GET endpoints, 7 POST/PATCH/PUT/DELETE endpoints, plus 8 `/oapi/` webhook/stream endpoints (3 GET + 5 write). The READ and WRITE tables below keep `/oapi/` grouped under WEBHOOK + STREAM, so they list the 32 non-webhook GET endpoints and 2 non-webhook write endpoints separately.

## READ (35 GET endpoints total; 32 non-webhook rows below)
| # | Method | Path | Category |
|---|--------|------|----------|
| 1 | GET | `/twitter/article` | tweet |
| 2 | GET | `/twitter/community/get_tweets_from_all_community` | community |
| 3 | GET | `/twitter/community/info` | community |
| 4 | GET | `/twitter/community/members` | community |
| 5 | GET | `/twitter/community/moderators` | community |
| 6 | GET | `/twitter/community/tweets` | community |
| 7 | GET | `/twitter/list/followers` | list |
| 8 | GET | `/twitter/list/members` | list |
| 9 | GET | `/twitter/list/tweets` | list |
| 10 | GET | `/twitter/list/tweets_timeline` | list |
| 11 | GET | `/twitter/spaces/detail` | other |
| 12 | GET | `/twitter/trends` | trend |
| 13 | GET | `/twitter/tweet/advanced_search` | tweet |
| 14 | GET | `/twitter/tweet/quotes` | tweet |
| 15 | GET | `/twitter/tweet/replies` | tweet |
| 16 | GET | `/twitter/tweet/replies/v2` | tweet |
| 17 | GET | `/twitter/tweet/retweeters` | tweet |
| 18 | GET | `/twitter/tweet/thread_context` | tweet |
| 19 | GET | `/twitter/tweets` | tweet |
| 20 | GET | `/twitter/user/batch_info_by_ids` | user |
| 21 | GET | `/twitter/user/check_follow_relationship` | user |
| 22 | GET | `/twitter/user/followers` | user |
| 23 | GET | `/twitter/user/followings` | user |
| 24 | GET | `/twitter/user/info` | user |
| 25 | GET | `/twitter/user/last_tweets` | user |
| 26 | GET | `/twitter/user/mentions` | user |
| 27 | GET | `/twitter/user/search` | user |
| 28 | GET | `/twitter/user/tweet_timeline` | user |
| 29 | GET | `/twitter/user/verifiedFollowers` | user |
| 30 | GET | `/twitter/user/followers_ids` | user |
| 31 | GET | `/twitter/user_about` | other |
| 32 | GET | `/twitter/user/subscriptions` | user |

## WRITE (7 write endpoints total; 2 non-webhook rows below)
| # | Method | Path | Category |
|---|--------|------|----------|
| 33 | POST | `/twitter/list/add_member` | list |
| 34 | POST | `/twitter/list/remove_member` | list |

## WEBHOOK + STREAM (8 endpoints: 3 GET + 5 write)
| # | Method | Path | Category |
|---|--------|------|----------|
| 35 | GET | `/oapi/my/info` | other |
| 36 | POST | `/oapi/tweet_filter/add_rule` | webhook |
| 37 | DELETE | `/oapi/tweet_filter/delete_rule` | webhook |
| 38 | GET | `/oapi/tweet_filter/get_rules` | webhook |
| 39 | POST | `/oapi/tweet_filter/update_rule` | webhook |
| 40 | POST | `/oapi/x_user_stream/add_user_to_monitor_tweet` | stream |
| 41 | GET | `/oapi/x_user_stream/get_user_to_monitor_tweet` | stream |
| 42 | POST | `/oapi/x_user_stream/remove_user_to_monitor_tweet` | stream |
