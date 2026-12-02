# daily_econ_compass_media

Public media hosting for the Instagram account `@daily_econ_compass` (오늘의 경제 나침반).

Videos published through the official Instagram Content Publishing API (Meta Graph API)
are served to Meta from the `media/` folder of this repository over
`https://raw.githubusercontent.com/Aleeworld/daily_econ_compass_media/main/media/<file>`.

- `media/` — the Reels MP4 files sent to the Instagram API. Files are 6-second,
  9:16, H.264 clips created for the account.
- No credentials, tokens, or account data are stored in this repository.

The publishing script lives outside this repository (`scripts/ig_api_publish.py`
in the workspace) so that no secrets ever reach GitHub.
