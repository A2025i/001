# GDA - Digital Project Dashboard

Files: index.html, style.css, script.js (no build step).

## Publish on GitHub Pages
1. Create a new repository and upload all three files to the root.
2. Settings > Pages > Source: "Deploy from a branch", branch main, folder / (root).
3. Open https://YOUR-USER.github.io/YOUR-REPO/ (HTTPS).

Initial password: ai09 (change it in Admin Settings).
Data is stored in the browser (localStorage). Use Admin Settings > Download backup regularly.

## Save data online (GitHub)
1. GitHub > Settings > Developer settings > Fine-grained tokens: create a token for this repository only, permission "Contents: Read and write".
2. Open the portal > Admin Settings > Online save (GitHub): enter username/repo, branch, data file (data.json) and the token, then Save settings.
3. Use the Save button in the top bar (or tick automatic saving). The data is committed to data.json in the repository.
4. A new browser or device loads data.json automatically on first visit. Use "Load from GitHub" to refresh an existing browser.
Note: if the repository is public, data.json is public. The token is stored only in the browser where you enter it.

## Free SQL database (Supabase) - recommended
1. Create a free project at https://supabase.com.
2. SQL Editor: paste the script shown in Admin Settings > Cloud database and click Run.
3. Authentication > Users > Add user (email + password, auto confirm).
4. Project Settings > API: copy the Project URL and the anon public key.
5. Portal > Admin Settings > Cloud database: enter URL, key, email, password > Save settings > Connect and test.
6. Tick "Save automatically". From now on, logging in loads the data from the database and every change is saved to it.

## 3D Analytics
Sidebar > 3D Analytics shows four rotatable 3D charts (three.js loaded from cdnjs).
