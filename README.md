# GitHub Pages Deployment

This folder is ready to publish as a static GitHub Pages site.

## Files

- `index.html`: site entry page for GitHub Pages
- `prompt_director_template.html`: redirect to `index.html`
- `.nojekyll`: disables Jekyll processing
- `.gitignore`: keeps temp files and large local assets out of git by default

## Quick Publish

1. Create a new GitHub repository.
2. Upload these files or push this folder to the repository.
3. In GitHub, open `Settings` -> `Pages`.
4. Under `Build and deployment`, choose `Deploy from a branch`.
5. Select branch `main` and folder `/ (root)`.
6. Save and wait for the Pages URL.

## Suggested Local Flow

```bash
git init
git branch -M main
git add index.html prompt_director_template.html README.md .gitignore .nojekyll
git commit -m "Prepare GitHub Pages site"
git remote add origin <your-repo-url>
git push -u origin main
```
