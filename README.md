KEYOMII + SUNJEA TWO-LINK CHAT

FILES
- keyomii.html: give this page link to Keyomii. Her messages are sent as Keyomii.
- sunjea.html: keep this page link for yourself. Your messages are sent as Sunjea.

BOTH PAGES USE THE SAME FIREBASE DATABASE PATH:
privatePairChat/messages

GITHUB PAGES
1. Upload keyomii.html and sunjea.html to the root of the same public GitHub repository.
2. Enable GitHub Pages from Settings > Pages > Deploy from a branch > main > /(root).
3. Your links will be:
   https://YOUR-USERNAME.github.io/REPOSITORY-NAME/keyomii.html
   https://YOUR-USERNAME.github.io/REPOSITORY-NAME/sunjea.html
4. Replace YOUR-USERNAME and REPOSITORY-NAME with your actual values.

FIREBASE
1. In BOTH HTML files, replace firebaseConfig placeholder values with the same Firebase Web App config.
2. Enable Realtime Database and Anonymous Authentication.
3. The database path used is privatePairChat/messages.
4. Starter rules (easy setup, NOT private/secure against strangers):
{
  "rules": {
    "privatePairChat": {
      "messages": {
        ".read": "auth != null",
        ".write": "auth != null"
      }
    }
  }
}

IMPORTANT SECURITY NOTE
These two pages have fixed display names, but the pages are public and anonymous authentication plus these simple rules do not prove who is using each link. Anyone who gets either link may be able to send a message as that page's fixed name. Do not use this setup for sensitive/private information. For stronger identity protection, set up separate Firebase sign-in accounts and rules that restrict each account to its own UID; this needs an additional Firebase security setup.