# MediaSnap

MediaSnap is a desktop app for saving media from public Instagram profiles, YouTube channels, LinkedIn pages and Facebook pages. Paste a URL or an Instagram username and it downloads the files into folders. Instagram posts are tracked in a local SQLite database, so running it again on the same profile only fetches new posts.

It's written in Python with a Tkinter (ttkbootstrap) interface, and runs on macOS, Windows and Linux.

## Platform support

| Platform  | Profiles / channels | Single posts | Login |
|-----------|---------------------|--------------|-------|
| Instagram | Yes (public)        | Yes          | For profiles; single public posts may work without |
| YouTube   | Yes                 | Yes          | No |
| LinkedIn  | People and companies | No          | Required |
| Facebook  | Public pages, up to 50 posts by default | Not yet | No |
| Pinterest | Not yet             | Not yet      | – |

Pinterest appears in the app, but the downloader behind it hasn't been written.

## Install

You need Python 3.10 or newer with Tk.

```bash
git clone https://github.com/Jeremy-Gitau/MediaSnap.git
cd MediaSnap
python3 -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Install ffmpeg too if you want the best YouTube quality (`brew install ffmpeg` on macOS).

## Run

```bash
python app.py
```

Inputs look like this:

```
uber                                      Instagram username
https://instagram.com/uber
https://www.youtube.com/@MrBeast
https://www.linkedin.com/in/username
https://www.linkedin.com/company/name
```

`python scripts/view_history.py` prints past downloads.

## Logging in

LinkedIn and Instagram profiles need an account. Single public Instagram posts may work without one.

For Instagram, run this once before downloading a profile. It saves a session cookie, not your password.

```bash
python scripts/login.py
```

For LinkedIn, paste a LinkedIn URL into the app and it will ask you to log in. Your password is saved encrypted, but the key sits in the same folder, so this won't stop someone who can read your files.

There is also `scripts/linkedin_login.py`, but it saves your LinkedIn password **unencrypted**. Use the app's login instead.

Saved logins live in `.sessions/`. Don't share that folder; delete it to remove them.

## Where files go

The app asks where to save each time you start a download. A single post or video goes straight into the folder you choose. Profiles and channels get their own subfolders inside it:

```
<folder you choose>/
├── <instagram username>/
│   ├── reels/
│   ├── images/
│   ├── carousel/     posts with several items
│   └── tagged/       posts with hashtags in the caption
├── youtube/<channel>/
├── linkedin/<profile or company>/
│   ├── posts/
│   ├── articles/     profiles only
│   ├── videos/
│   └── documents/
└── facebook/<page>/
    ├── photos/
    └── videos/
```

Instagram profile posts that were already recorded are skipped even if you choose a different folder.

The database (`mediasnap.db`), logs (`logs/`) and saved logins (`.sessions/`) stay in the project folder, or in `~/.mediasnap` for packaged builds.

## Building an executable

```bash
python scripts/build_local.py
```

This uses PyInstaller and the spec file for your OS, and puts the result in `dist/`. GitHub Actions builds all three platforms on pushes to `main`, and attaches the builds to a release when you push a `v*` tag. See [BUILD.md](BUILD.md).

## More docs

- [Architecture](docs/ARCHITECTURE.md)
- [LinkedIn setup and risks](LINKEDIN_SETUP.md)
- [Using a VPN](VPN_SETUP.md)

## Before you use it

Automated downloading may break a platform's terms of service. LinkedIn in particular can restrict or ban accounts for it, and any of these sites may rate-limit you. Only download what you have the right to keep.

## License

MIT. See [LICENSE](LICENSE).
