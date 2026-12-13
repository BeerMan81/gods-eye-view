- Keep API keys in `.env.local` and settings in `.env`. `.env.example` now
  opens with a SECRETS section and a SETTINGS section, each key linked to
  where it comes from; `npm run env:init` creates both files (the keys file
  owner-only) and moves each key line in an existing `.env` into its
  placeholder in `.env.local`, printing names only. Provider Settings saves
  to `.env.local` and removes the key from `.env`, the setup doctor names
  the file each key came from and warns while a key is still in `.env`, and
  the `tools/` scripts read `.env.local`. The launchers no longer pass
  OpenSky's retired username/password, and the Pinokio template gains the
  same two sections (BeerMan81, #1644). Repeated key assignments in an
  existing `.env` now keep the latest nonblank value active after migration,
  preserving the earlier value as a comment. Under `dev-fresh.sh`, Provider
  Settings now also shows Gemini, Mapillary, Liveuamap and World News API
  keys exported in the shell as managed outside the panel, an empty export
  in the shell no longer hides any key set in `.env.local`, and a Mapillary
  token in the macOS Keychain is read, as the setup doctor says.
  `dev-secure.sh` now reads keys and OpenSky settings from `.env.local` and
  `.env` too. `env:init` restricts `.env.local` to your account on Windows
  as well (an owner-only ACL, as Provider Settings does), and `env:init` and
  the setup doctor now run when started through a symlinked or junction
  folder. Under Pinokio, the app's `ENVIRONMENT` file now decides every key,
  Install and Start restrict it to your account, and the install report
  names keys left in the checkout's `.env` or `.env.local`, which Pinokio
  doesn't read: Gemini, Mapillary, Liveuamap and World News API keys kept
  there before need adding in Provider Settings, and TfL, Ontario 511,
  Ottawa camera and GitHub keys in `pinokio/ENVIRONMENT` by hand. The setup
  doctor reports Gemini, OpenAQ, Liveuamap and World News API keys, and on
  macOS and Linux warns when other accounts can read `.env.local`.
