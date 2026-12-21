# WRITE Endpoints (2 non-webhook endpoints)

> Historical reference only. TwitterAPI.io permanently shut down on December 19, 2026. Do not run these examples.

Only the list member operations below appeared in the last OpenAPI snapshot for this category. The 5 `/oapi/` write endpoints are documented in `webhook-stream-endpoints.md`. Former account-action and login paths are no longer listed; their runtime availability is unverified.

## List Actions

**Add Member to List** `POST /twitter/list/add_member`
```bash
curl -s -X POST "https://api.twitterapi.io/twitter/list/add_member" \
  -H "X-API-Key: $TWITTERAPI_IO_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "auth_session": "SESSION",
    "list_id": "LIST_ID",
    "user_name": "USERNAME",
    "proxy": "http://user:pass@host:port"
  }'
```
Body: `auth_session` (required), `list_id` (required), `user_id` OR `user_name` (at least one required), `proxy` (required)
Note: The current spec still requires `auth_session`, but no longer documents its login flow. Do not assume new sessions can be obtained.

**Remove Member from List** `POST /twitter/list/remove_member`
```bash
curl -s -X POST "https://api.twitterapi.io/twitter/list/remove_member" \
  -H "X-API-Key: $TWITTERAPI_IO_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "auth_session": "SESSION",
    "list_id": "LIST_ID",
    "user_name": "USERNAME",
    "proxy": "http://user:pass@host:port"
  }'
```
Body: `auth_session` (required), `list_id` (required), `user_id` OR `user_name` (at least one required), `proxy` (required)
Note: The current spec still requires `auth_session`, but no longer documents its login flow. Do not assume new sessions can be obtained.
