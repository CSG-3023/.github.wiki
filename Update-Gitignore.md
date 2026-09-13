
The raw URL for your Gist is:
`[https://gist.githubusercontent.com/ProfessorAkram/ec7d0198ce38cc4b321c66712f41e1c9/raw](https://gist.githubusercontent.com/ProfessorAkram/ec7d0198ce38cc4b321c66712f41e1c9/raw)`

---

### Instructions to Share with Students

#### Option 1: Terminal / Command Line (Recommended)

Have students open their terminal (or Git Bash on Windows) inside their project repository root folder and run the command matching their OS:

* **macOS / Linux / Git Bash:**
```bash
curl -sSL https://gist.githubusercontent.com/ProfessorAkram/ec7d0198ce38cc4b321c66712f41e1c9/raw -o .gitignore

```


* **Windows (PowerShell):**
```powershell
Invoke-WebRequest -Uri "https://gist.githubusercontent.com/ProfessorAkram/ec7d0198ce38cc4b321c66712f41e1c9/raw" -OutFile ".gitignore"

```



#### Option 2: Manual Download / Copy-Paste

1. Open the Gist in a browser: [ProfessorAkram Gist](https://gist.github.com/ProfessorAkram/ec7d0198ce38cc4b321c66712f41e1c9)
2. Click the **Raw** button at the top right of the code block.
3. Save the file (or copy the text into a file named `.gitignore` in the root of the local project directory).

---

### Committing the Update

Once the `.gitignore` file is updated locally, students need to stage, commit, and push the change:

```bash
git add .gitignore
git commit -m "Update .gitignore baseline rules"
git push

```

> **Note for Students:** If files listed in the new `.gitignore` were **already committed** to Git previously (e.g., `.vscode/` or build files), Git will continue tracking them. To stop tracking already-committed files without deleting them locally, run:
> ```bash
> git rm -r --cached .
> git add .
> git commit -m "Untrack files matching updated .gitignore"
> git push
> 
> ```
> 
>
