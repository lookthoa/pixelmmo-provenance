# FILE_GROUPS.md — where this project's files live

ไทยสั้นๆ: ทุกไฟล์ในโปรเจกต์นี้อยู่ชุด GitHub ทั้งหมด ไม่มีชุด Drive และไม่มีชุดขยะ

What it is: public, append-only provenance log (audio copies + sprite hashes) for the game's AI-generated assets.
GitHub repo: https://github.com/lookthoa/pixelmmo-provenance (PUBLIC — never put a secret or private file here).

Machine-wide standard: `D:\Drive\BOT\FILE_GROUPS.md` (three groups: GitHub / Drive / Junk).

## GitHub (default)

Everything: `README.md`, `audio/` (101 files, ~54 MB in total, every file under 50 MB),
`sprite_hashes.json`, this file, `AGENTS.md`. New entries are added by `tools/update_provenance.py`
in the main game repo (it commits with `git add -A` and pushes).

## Drive

None. (No secrets, no file over 50 MB, no Docker mount.)

## Junk

None. No build output, cache or dependency folder; no junctions.

## Skipped, still on Drive

None.
