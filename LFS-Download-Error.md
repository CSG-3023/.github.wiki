# Git LFS Recovery
<img width="720" height="auto" alt="repo-error" src="https://github.com/user-attachments/assets/dadbd627-6716-4bf0-afdf-2b140a5c0605" />

## Why This Is Happening

Git LFS uses small pointer files in the repository to reference large files stored separately. If the actual LFS file was never uploaded, Git cannot download it and may show files as deleted or staged for deletion.

## Step-by-Step Recovery

Run these commands on your current branch. **Do not switch branches first.**

### 1. Initialize LFS
`git lfs install --force`

### 2. Fetch Valid LFS Objects
`git lfs fetch -X "Sandbox-Unity/Assets/TutorialInfo/Icons/*"`

`git lfs checkout`

### 3. Check Status
`git status`

### 4. Unstage Deletions
`git restore --staged .`

### 5. Temporarily Exclude PNG Downloads
`git config lfs.fetchexclude "*.png"`

### 6. Restore Working Tree
`git restore .`

### 7. Remove Temporary Exclusion
`git config --unset lfs.fetchexclude`

### 8. Verify
`git status`