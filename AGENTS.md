Where files live: FILE_GROUPS.md (three groups; junk folders are junctions to E:)
Secrets: never write a password, token, API key, PIN or connection string into a tracked file. Put it in `.env` (git-ignored, listed in `.vault`) and read it from the environment; commit only `.env.example` with placeholders. Check `git diff --cached` for secrets before every commit.
