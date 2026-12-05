# Sticky Codes

A small website for coding field notes and interviews with sticky notes, alone or with collaborators. Built for a handful of users.

- The website is a set of static files (this folder). GitHub Pages can host it.
- Sign-in, storage and live collaboration use a free Firebase project that you own.
- Every project is encrypted in the browser with a passphrase. Firebase stores only unreadable text.

## One-time setup (about 15 minutes)

### 1. Create the Firebase project
1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Add a project. Any name works. You can turn Google Analytics off. Stay on the free Spark plan.
3. **Authentication** > Get started > Sign-in method: enable **Google** and **Email/Password**.
4. **Firestore Database** > Create database > choose a location near you > start in **production mode**.
5. Firestore Database > **Rules**: replace everything with the contents of `firestore.rules` from this folder, then **Publish**.
6. Project settings (gear icon) > Your apps > **Web app** (`</>`): register an app. Hosting is not needed. Copy the `firebaseConfig` values.

### 2. Connect the site to it
Open `firebase-config.js` and replace the four `PASTE_...` values with the ones from step 6. These values are identifiers, not passwords, and are meant to be public.

### 3. Publish on GitHub Pages
1. Create a repository (for example `sticky-codes`) and upload every file in this folder, including the `vendor` folder and `.nojekyll`.
2. Repository Settings > Pages > Deploy from a branch > `main`, folder `/ (root)`.
3. Your address will be `https://<your-github-name>.github.io/<repository-name>/`.

A free GitHub account needs a public repository for Pages. That is fine here: the repository holds only the app, never any notes.

### 4. Allow that address to sign in
Firebase console > Authentication > Settings > **Authorized domains** > Add domain: `<your-github-name>.github.io`.

### 5. Set the administrator
In the Firestore console create collection `app`, document `access`. Set `admin` (string) to your lowercase sign-in email and `emails` (array) to that same string as its first entry. Sign in on the site with that address. Then use **Who can create projects** to add the email addresses of people who may start their own projects.

## Temporary boards

When Firebase is unconfigured, open a temporary board to code in one tab. Export a full backup before closing or refreshing. Restore it in a new board to keep working, or export a read-only HTML file to share. Neither export is encrypted.

## Using it
- **New project:** give it a name and a passphrase of at least 12 characters.
- **Working together:** open the project, click its name in the top bar, and add a member's email address. They sign in with that address and enter the passphrase, which you tell them in person or by phone.
- **Moving a board over from the Claude version:** there, use Export > Full backup > Save file. Here, open a new project and use Export > Full backup > Restore from a backup file.
- **Backups:** Export > Full backup saves an unencrypted copy of the project to your computer. Keep one, stored somewhere your data plan allows.

## What is protected, and what is not
- Encrypted before leaving the browser: source text and titles, pictures, themes, codes, definitions, coded passages, and the project name. Encryption is AES-256-GCM with a random key per project; the passphrase protects that key through PBKDF2 (600,000 rounds).
- Not encrypted: members' email addresses, who owns a project, how many items it has, and when each was last changed.
- The passphrase is never sent anywhere. Nobody can reset it. If every member forgets it, the project cannot be recovered.
- "Remember on this device" stores the unlocked key in that browser. Untick it on shared computers.
- Anyone who is a member and has the passphrase can read, export and copy the project. Choose members accordingly.
- Exports (Excel, read-only page, backup) are plain files on your computer and are not encrypted.

## Limits
- Free Firebase plan: about 50,000 document reads and 20,000 writes a day. Opening a project reads each of its items once, so a project with 2,000 coded passages costs about 2,000 reads per opening.
- One source or picture can be at most about 700 KB of text after encoding. Pictures are reduced automatically.
- If two people change the same sticky note at the same moment, the later change wins. Different notes, codes and passages never overwrite each other.

## Files
- `index.html`: the whole app.
- `firebase-config.js`: your Firebase settings.
- `firestore.rules`: the access rules to paste into Firebase.
- `vendor/`: the Firebase and JSZip libraries, version-pinned copies.

## Site storage

The administrator’s project menu shows the last measured size of the shared default Firestore database, including indexes, against the 1 GiB free storage allowance. At 80% the app suggests planning an upgrade, and at 95% it warns that the database is near capacity. This is a storage indicator only. It does not measure daily reads or writes, or change billing.

The site administrator can choose **Refresh from Google** to read the Firestore data-and-index storage metric using Google Cloud Monitoring. Only the aggregate byte count and the sample time are saved to `app/storage`. The Monitoring token stays in memory. While that administrator tab is visible it checks every ten minutes until the authorization expires. Only the site administrator can read the measurement or see the meter and warnings. No reading is reported as unknown, never as zero.
