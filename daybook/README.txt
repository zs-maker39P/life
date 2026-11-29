DAYBOOK - install on your phone
================================

What is in this folder
  index.html            the whole app
  manifest.webmanifest  makes it installable
  sw.js                 makes it work offline
  icons/                app icons

Step 1: put the folder online (once)
  The app must be served over https for installing and encryption to work.
  Opening index.html straight from your files will not work.
  Any static host is fine. Easiest options:
    - Netlify: go to app.netlify.com/drop and drag this whole folder in.
    - Cloudflare Pages: Workers & Pages > Create > Pages > Upload assets.
    - GitHub Pages: put the files in a repository and turn on Pages.
  The hosted files contain only the app. None of your data is ever on the host.

Step 2: install it
  iPhone:   open the address in Safari > Share > Add to Home Screen.
  Android:  open the address in Chrome > menu > Install app.
  Do the install from the address you will keep using. Data is stored per
  address, so a different address means an empty app.

First launch
  You choose a 4-digit passcode. Everything you enter is encrypted
  with it before it is saved on the phone. A forgotten passcode cannot be reset.

Backups
  Settings > Export backup saves an encrypted file. Restore it on the lock
  screen or in Settings. You need the passcode the backup was made with.

Updating the app later
  Replace the files on your host. Change CACHE = 'daybook-v1' in sw.js to a
  new name (for example daybook-v2) so phones pick up the new version.
