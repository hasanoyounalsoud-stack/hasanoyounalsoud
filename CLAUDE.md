# Instructions for AI assistants and contributors

## DO NOT DELETE `training/`

`training/` is a live, in-use web app (https://hsnoals.com/training/): the private
training site for Hasan and his trainees (workout logging, exercise videos, progress).
It is wired to a Supabase project and real trainee accounts.

- It is NOT unused, even though no other page links to it. It is reached directly by URL
  and installed on users' phones as a home-screen app.
- Never delete, move, or "clean up" `training/`, `.github/workflows/training-keepalive.yml`,
  or `training/supabase/`, even when removing "unused files".
- Do not rename the folder: the URL `/training/` must keep working.
- If a cleanup is requested, leave `training/` untouched and ask the owner first.
