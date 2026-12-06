# The Honest Question

A Go website with a private Markdown editor for posts.

## Set up and run

Create `config/.env` with your own values:

```dotenv
ADMIN_USERNAME=your-admin-name
ADMIN_PASSWORD=replace-with-a-long-unique-password
SESSION_SECRET=replace-with-a-random-secret-at-least-32-characters
PORT=8818
```

Run `make run` and open <http://localhost:8818/admin>. The credentials are required; the site will not start without them. Set `PORT` only if you need a different local port. The Docker image exposes port 8818, so keep that port for Uppr.

Write a title, hashtags such as `#faith #questions`, a summary, and a Markdown body. You can also upload an image for the post; FFmpeg fits the whole image into a 1200 × 675 JPEG thumbnail, adding white padding as needed without cropping. JPG, PNG, WebP, GIF, HEIC, and other formats supported by FFmpeg work, with a 20 MB upload limit. Replace or remove the image from the editor. Article pages include Open Graph and Twitter card metadata so supported sharing services can preview the article title, summary, and uploaded image. Preview URLs use the public HTTPS domain `thehonestquestion.com`; services may cache previews after an image changes. The preview updates while you type. Leave the article URL empty to generate it from the title, or set and edit it in the post editor. Changing a URL changes its public link. Save as a draft or check **Publish this post** to make it appear on the public site. Existing articles are copied into the database on first start and can then be edited or deleted in the admin area. Readers can search posts and filter them by hashtag on the home page. Existing category labels are converted to hashtags when the database is upgraded.

Posts, comments, login sessions, contact messages, and abuse counters are stored in `data/main.sqlite` (mode `0600`). Five failed sign-ins from one IP within 24 hours block further attempts until the oldest attempt expires. Sessions expire after 12 hours, and expired rows are removed on startup or login. Generate `SESSION_SECRET` with a secure random source, keep it private, and keep it stable across restarts. Changing it signs out existing sessions.

Contact notes are visible only to signed-in admins at `/admin/messages`. The contact form has a hidden bot trap and allows at most three accepted notes per IP in a rolling 24-hour window. Old counter rows are purged during checks. Notes are retained for up to one year, with only the newest 1,000 kept. On startup, an existing `data/questions.jsonl` is imported into SQLite once and removed after a successful import. Back up `data/` before upgrading if you need a separate copy of older notes.

By default, IP limits use the direct connecting address. If the app is behind a reverse proxy, set `TRUSTED_PROXY_CIDRS` to that proxy's exact IP or network, and configure it to append or replace `X-Forwarded-For`. Only trusted peers' forwarded addresses are used. Keep direct access to the app restricted to the proxy; configure edge rate limiting there too.

To publish a local database, open **Database** in the admin navigation (`/admin/database`), choose your local `data/main.sqlite`, confirm replacement, and select **Validate and replace database**. Stop the local site before copying the file (if using WAL mode, checkpoint it first). Uploads are limited to 100 MB and must pass SQLite integrity checks and match all current schema objects. Replacement happens in one transaction; a failure leaves the live database unchanged. A private full backup is saved under `data/backups/before-replacement-*.sqlite` before each replacement. Uploaded posts, contact messages, contact submission counters, and metadata replace the live contents; production sessions and login failure counters remain. Published articles appear immediately, while drafts stay private. Image files are separate: upload missing thumbnails using each post's editor. Keep only the backups you need; they contain private data and are not automatically deleted.

Converted post images are stored in `data/uploads/`. Back up the whole `data/` directory to preserve posts, images, and contact notes. `config/` and `data/` are ignored by Git and excluded from the Docker image.

## Uppr

The Docker image includes FFmpeg and a HEIC decoder, and listens on `0.0.0.0:8818`. For local runs, install FFmpeg and ensure `ffmpeg` is on your `PATH`. For HEIC uploads locally, also install `heif-convert`. Uppr mounts `config/` at `/app/config` and `data/` at `/app/data`. The app loads `/app/config/.env` and uses `/app/data/main.sqlite` inside the container. The container runs as UID/GID `1000:1000`, matching the Uppr workspace owner; mounted `config/.env` must be readable by that UID, and `data/` must be writable by it. Keep `config/.env` private (`0600`). If you copy deployment files from another machine, ensure they belong to UID/GID `1000:1000`. HTTPS certificates are managed by the Uppr reverse proxy, which forwards HTTP to port `8818`; the application does not load a certificate. If HTTPS is unavailable, first check that the container stays running and that the proxy targets port `8818`. `schema.json` describes every supported setting.

## Tests

```sh
make test
```

## Comments and email

Published articles have public comments at the bottom. A visitor sees one comment field with a 500-character limit. The form includes hidden bot traps and a signed timestamp; submissions made within five seconds of opening the article are quietly discarded. SQLite enforces one comment per article and client IP. Visitors cannot edit or delete comments. Admins can review and delete comments from `/admin/comments`; the list shows the article, submission time, and comment text without identifying the visitor. Deleting an article also deletes its comments; changing its URL keeps them. IP limits use the trusted proxy setting described above.

The home page contact form still saves each accepted note to the private admin inbox. To also email each accepted note through egate, register this site as an app in egate, configure its sender, recipient, and subject under **Outbound email settings**, then set `EGATE_HOST` and `EGATE_API_KEY` in `config/.env`. Use `https://egate.englandsoftware.com` as the host. The message body includes the visitor's address for a manual reply; egate controls the reply-to address. The site sends from the server with a five-second timeout and passes the validated visitor IP for egate's per-IP allowance. An egate failure is logged; the note remains available in the admin inbox. The gateway's acceptance response does not guarantee delivery.
