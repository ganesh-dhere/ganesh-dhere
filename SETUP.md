# Setup guide

## 1. Create the profile repository

Create a **public** repository named exactly `ganesh-dhere`. This is the special GitHub profile README repository:
https://github.com/ganesh-dhere/ganesh-dhere

## 2. Upload the profile files

Upload:
- `README.md`
- `assets/banner.png`
- `.github/workflows/pacman.yml`

Keep the folder paths unchanged.

## 3. Add the Pac-Man generator source

The workflow expects `src/generate.mjs` and the rest of the `src/` directory from:
https://github.com/gregkozakiewicz/pacman-contribution-graph

Copy that repository's `src/` folder into the root of your `ganesh-dhere/ganesh-dhere` profile repository. The workflow file in this package is based on that project's documented workflow.

## 4. Allow GitHub Actions to publish the SVG

In your profile repository:
1. Open **Settings → Actions → General**.
2. Find **Workflow permissions**.
3. Select **Read and write permissions**.
4. Save.

## 5. Run the workflow

1. Open the **Actions** tab.
2. Select **Generate Pac-Man contribution graph**.
3. Click **Run workflow**.
4. When it completes, it publishes `pacman.svg` to the `output` branch.
5. The README embeds it from:
   `https://raw.githubusercontent.com/ganesh-dhere/ganesh-dhere/output/pacman.svg`

The scheduled workflow regenerates it twice a day.

## 6. Final checks

- Replace or add direct links for project repositories when you have confirmed their exact repository URLs.
- Check the stats cards after the first profile page load. Third-party stats services can occasionally be unavailable or rate-limited.
- Pin up to six of your strongest repositories on your GitHub profile.
