# Holly Poppins — hollypoppins.com

Holly's availability and booking site. This repo is a **theme** of [GroveMinder](https://github.com/gizmo2222/groveminder): it holds only what is specific to hollypoppins.com. The pages, `site-core.js`, the PHP endpoints, the email templates and the Firestore rules belong to GroveMinder. The deploy fetches them at a pinned version every time, so nothing here is a copy of the product.

## Files

| File | Purpose |
|---|---|
| `site-config.js` | Everything specific to this site: Firebase project, name, tagline, theme, wording, default services and FAQ. Data only |
| `umbrella.png` | Hero image (named by `heroImage` in `site-config.js`) |
| `.github/workflows/deploy.yml` | Deploys on push to `main`. Pins the GroveMinder version (`ref`) |
| `.github/known_hosts` | Pinned SSH host keys for hollypoppins.com |

To change how the site looks or works beyond these files (layout, forms, admin panel, emails), change GroveMinder. Tag a new version there. Then upgrade this site (below).

## Editing the site

Edit `site-config.js`. The GroveMinder README documents the options under [Making a theme](https://github.com/gizmo2222/groveminder#4-making-a-theme). For this site:

- `theme: "coastal"` is Holly's palette: navy `#1B2A4A`, gold `#D4AF37`, cream `#FAF6ED`. To move one colour away from the preset, add a key to `colors`.
- `themePicker: false` fixes the site on that theme and hides the Appearance section in the admin panel. To let the admin switch between the presets of GroveMinder, remove the line.
- `heroImage: "umbrella.png"` shows the umbrella in the hero. The deploy uploads the file named here. List any other image in `THEME_FILES` in `deploy.yml`.
- `copy` holds Holly's wording (nav labels "Book Me" / "Ask Holly", form placeholders, the rates intro). Anything that you leave out uses the neutral default of GroveMinder.
- Keep `projectId` and `siteName` in double quotes, because the PHP endpoints read them from this file.

You manage the services, FAQ, testimonials, contact and payment details in the admin panel (`/admin.html`). Firestore saves them. The defaults in `site-config.js` show only until the admin saves something.

## Preview

With this repo and a GroveMinder checkout side by side, run this command from this folder. It needs Python:

```powershell
..\groveminder\tools\preview.ps1 -Theme .
```

Then open `http://localhost:8080/` and `http://localhost:8080/admin.html` (add `-Port 8123` for another port). The preview uses the GroveMinder files as they are in that checkout. They can be newer than the pinned version. The preview does not run PHP, so it sends no emails. But the pages talk to the real `holly-poppins` Firebase project. A form that you submit, or a change that you save in the admin, is real.

## Deploy

```powershell
git push
```

A push to `main` (or **Run workflow** on the Actions tab) checks out this repo and GroveMinder at the pinned version. Then `tools/deploy.sh` of GroveMinder uploads the pages and PHP of the product, `site-config.js` of this repo and `umbrella.png` to hollypoppins.com over SFTP.

GitHub secrets on this repo:

| Secret | Value |
|---|---|
| `SFTP_USER` | The hosting (SFTP) username |
| `SSH_PRIVATE_KEY` | The deploy key (see [Deploy key](https://github.com/gizmo2222/groveminder#5-deploy-key-ssh) in the GroveMinder README) |
| `SFTP_PASSWORD` | Optional. The deploy uses it only if the server refuses the key. Delete it when the key works |

The deploy refuses to upload to a server whose keys are not in `.github/known_hosts`. If the host changes its keys, refresh the file:

```powershell
cmd /c "ssh-keyscan hollypoppins.com > .github\known_hosts"
```

## Upgrading GroveMinder

`.github/workflows/deploy.yml` pins the version:

```yaml
ref: v1.0.0
```

1. Change `ref` to the new GroveMinder tag (or a commit SHA).
2. Preview.
3. Push.

If the new version changed `firestore.rules`, publish the new rules too (Firebase console → Firestore → Rules, or `firebase deploy --only firestore:rules` from the GroveMinder folder). A push to GroveMinder itself never changes this site.

## Firebase

The site uses the `holly-poppins` Firebase project (Firestore and email/password Auth). The [GroveMinder README](https://github.com/gizmo2222/groveminder#setting-up-a-new-site) describes the project setup, the `admins` collection, the security rules, the admin features and the spam protection.
