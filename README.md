# Flat Calculator — GitHub Pages Ready

## Files
- `index.html` — calculator page
- `data/source.csv` — source file used for computations
- `.nojekyll` — keeps GitHub Pages simple for static hosting

## How it works
The page loads `data/source.csv` at runtime and computes price recommendations from that file.
If you replace `data/source.csv` with a newer file in the same format, the calculator will automatically use the new data.

## Publish on GitHub Pages
### Option 1 — GitHub web interface
1. Create a new GitHub repository.
2. Upload all files from this folder.
3. In repository settings, open **Pages**.
4. Set **Source** to **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`.
6. Save.

### Option 2 — Git locally
```bash
git init
git add .
git commit -m "Initial flat calculator"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git push -u origin main
```
Then enable GitHub Pages from `main` and `/(root)` in repository settings.

## Updating the dataset later
Replace `data/source.csv` with a newer CSV in the same column format, commit, and push.
