# Git LFS Recovery
<img width="720" height="auto" alt="repo-error" src="https://github.com/user-attachments/assets/dadbd627-6716-4bf0-afdf-2b140a5c0605" />

## Why This Is Happening

Git LFS uses small pointer files in the repository to reference large files stored separately. If the actual LFS file was never uploaded, Git cannot download it and may show files as deleted or staged for deletion.

## Step-by-Step Recovery

Run these commands on your current branch. **Do not switch branches first.**

### 1. Initialize LFS
`git lfs install --force`

### 2. Force-Add the Physical Binary File
`git add -f "Sandbox-Unity/Assets/TutorialInfo/Icons/URP.png"`

### 3. Commit the Restored Payload
`git commit -m "fix: restore missing LFS binary payload for URP.png"`

### 4. Push LFS Binaries to Remote
`git lfs push origin --all`

### 5. Push Commit to Remote Branch
`git push origin feat/Level-Design`

### 6. Pull Assets on New Clones
`git pull origin main`
`git lfs pull`

### 7. Verify
`git status`