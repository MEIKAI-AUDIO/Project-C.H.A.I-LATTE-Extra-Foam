# Project C.H.A.I LATTE — Web prototype

This folder contains the Unity browser build ready for GitHub Pages.

## Publish with GitHub Desktop

1. Choose **File → Add local repository** and select this folder.
2. Review the files, enter a commit summary, and choose **Commit to main**.
3. Choose **Publish repository**. Use a public repository for GitHub Pages on a free personal account.
4. On GitHub, open **Settings → Pages** and select **Deploy from a branch → main → / (root)**. Save.
5. Wait for deployment, then open **Visit site** in Pages settings. Share that URL.

Keep `index.html`, `Build`, `TemplateData` and `.nojekyll` together. Do not open `index.html` directly from disk to test the game; use an HTTP server or the published Pages link.

Use the arrow keys to move the bucket. Click the Ready/Next buttons or press Enter. The game is designed for a desktop or laptop keyboard. Results are shown to the player; no analytics or survey is connected.

## Rebuild

The editable Unity 6000.6.12f1 project is in:

`C:\Users\Luke Holdstock\Documents\ChatGPT\Companies House AI Plinko Game\AIPlinko`

Use **AI Plinko → Build for GitHub Pages** in Unity to update this folder, then commit and push the changes in GitHub Desktop. Restart the Unity Editor after the Input System package finishes importing so the new input backend takes effect.
