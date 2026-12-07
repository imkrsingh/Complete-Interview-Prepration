# GF4. What is .gitignore and how to stop tracking an already committed file

**Interview Answer (Simple):**
`.gitignore` is a plain text file that tells Git which files or folders not to track, such as `node_modules`, `.env`, or log files. However, if a file was already committed before adding it to `.gitignore`, Git will keep tracking it. To stop tracking it without deleting it from your computer, you remove it from Git's index using `git rm --cached` and commit that change.

**Key Points:**
- `.gitignore` only ignores untracked files; it does not untrack already committed files.
- Common entries include `.env`, `node_modules/`, `dist/`, and `*.log`.
- `git rm --cached <file>` removes the file from Git tracking while keeping it on disk.
- After running `git rm --cached`, commit the change so teammates also stop tracking it.

**Example:**
```bash
echo ".env" >> .gitignore
git rm --cached .env
git add .gitignore
git commit -m "Stop tracking .env"
```

**Hindi Summary:**
`.gitignore` file Git ko batati hai ki `node_modules` ya `.env` jaisi files ko track nahi karna hai.
Agar koi file pehle se commit ho chuki hai, toh `git rm --cached <file>` chalakar usse Git se untrack karte hain bina disk se delete kiye.
