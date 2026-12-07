# PitchMaster Pro

A single-page football tournament manager for small-sided formats (2v2 to 7v7). The app uses Firebase Authentication and Cloud Firestore.

## Run and publish

This is a static site. Open `index.html` in a browser for a quick local preview. To publish with GitHub Pages:

1. Create a GitHub repository and upload `index.html` and this `README.md` to its root.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and `/ (root)`, then save.
4. Wait for the Pages deployment to finish. GitHub will show the public site address in **Settings → Pages**.

## Firebase setup

The app already contains Firebase project configuration. Confirm that the Firebase Authentication sign-in method and Firestore database are enabled for that project, and that the Firestore rules match your intended access model before sharing the site. The app’s README that came in the archive included an example ruleset; review it in the Firebase console before applying it.

Admin login uses Firebase email and password. Use **Share This Cup** in the app to generate a viewer link for a tournament.
