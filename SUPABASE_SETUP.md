# Supabase setup checklist (backend remains outside the website ZIP)

Project URL: `https://vizpdqemuhlsijsqapps.supabase.co`

Browser publishable key is already configured in the website source. Do not add a service-role key to GitHub.

Required backend pieces for the current access flow:
- `version_access_settings` with `latest_free_version` (default `V1`).
- `one_time_access_codes` and `device_entitlements`.
- RPC `redeem_personal_code(p_code_hash text, p_device_token_hash text)`.
- Edge Functions: `check-access`, `redeem-access-code`, `manage-access-codes`, `manage-version-settings`.
- JWT verification OFF for public `check-access` and `redeem-access-code`; ON for both admin functions.
- Set the `ADMIN_USER_ID` secret to the administrator Auth user's UID.
- Admin functions must compare the verified JWT user ID with `ADMIN_USER_ID` server-side.
- `check-access` must return `allowed`, `hasPremiumAccess`, and `latestFreeVersion`; version comparison must support V0.1–V0.9, V1, V1.1–V1.9 and V2.

Removed: `universal_access_code`, `check-universal-code`, and `manage-universal-code`. The website does not call them. If these still exist in the project, they are not required by this release.

**Important:** The Admin Hub expects `manage-access-codes` action `stats` to return `stats` and a `history` array (or `codes` array) containing `id`, `created_at`, `redeemed_at`, and `revoked_at`. Generated plaintext codes are shown once; hashes cannot be converted back into old plaintext codes.
