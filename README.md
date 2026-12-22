# Venson Dsouza portfolio

Single-file portfolio site. Everything (fonts, scenes, scripts) is inside `index.html`.

## Publish on GitHub Pages
1. Create a repository, for example `venson-dsouza.github.io` (a user site) or `portfolio` (a project site).
2. Upload everything in this folder to the repository root: `index.html`, `.nojekyll` and this file.
3. In the repository go to Settings > Pages. Under "Build and deployment" choose "Deploy from a branch", pick the `main` branch and the `/ (root)` folder, then Save.
4. Wait about a minute. The site is at `https://<user>.github.io/` (user site) or `https://<user>.github.io/<repo>/` (project site).

## After it is live
- Contact form: it sends through FormSubmit. The first message triggers an activation email to the address behind the form alias. Click the link in that email once, then send a test message from the live page. The form does not work when `index.html` is opened as a local file.
- Resume buttons open the Google Drive file. In Drive, share it as "Anyone with the link can view".
- To change content, edit the scripts in the original project's `tools` folder and rebuild with `tools\package.ps1`.
