This guide walks you through setting up Git and connecting your projects on the remote server **moneta** to the Lab’s GitHub organization.

---

## 1. Generate and install an SSH key (only once per device)

1. **Log in to moneta** via SSH or your usual method.
2. **Generate a new SSH key** (if you don’t already have one for GitHub):
   ```bash
   ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
   ```

- When prompted for a file to save the key, press **Enter** to accept the default (`/users/your_username/.ssh/id_rsa`).
- When prompted for a passphrase, you can either:
  - Enter a secure passphrase (recommended). You’ll need to enter this each session (unless you use an SSH agent).
  - Press **Enter** to leave it empty (no passphrase).

3. **Print your public key**:
   ```bash
   cat ~/.ssh/id_rsa.pub
   ```
4. **Copy the entire output**, including the `ssh-rsa` prefix and your email suffix.
5. **Add the key to GitHub**:
   - Go to [GitHub: SSH and GPG keys](https://github.com/settings/keys).
   - Click **New SSH key**.
   - Set **Title** to something descriptive (e.g., `moneta`).
   - Paste your public key into the **Key** field.
   - Click **Add SSH key**.
6. **Verify the SSH connection**:
   ```bash
   ssh -T git@github.com
   ```
   You should see:
   > Hi `your-username`! You've successfully authenticated, but GitHub does not provide shell access.

---

## 2. Initialize your local repository on moneta

1. **Navigate to your project directory**:
   ```bash
   cd /proj/gibbons/your_project
   ```
2. **Initialize Git**:
   ```bash
   git init
   ```
   - Git will display the name of the initial branch (e.g., `main` or `master`).
   - To set `main` as the default for future repos:
     ```bash
     git config --global init.defaultBranch main
     ```
   - To rename the current branch to `main`:
     ```bash
     git branch -m main
     ```
3. **Create a **`.gitignore`** file** to exclude large or unnecessary files – Here's an example of what you might want to add:
   ```bash
   cat << 'EOF' > .gitignore
   data/
   fastq/
   work/
   *.tar
   .nextflow*
   *.log
   *.RData
   EOF
   ```
4. **Stage your files**:
   ```bash
   git add workflow.nf  # add any files you want to track
   ```
5. **Commit your changes**:
   ```bash
   git commit -m "Initial commit for your_project"
   ```

---

## 3. Create and link a remote GitHub repository

1. **On GitHub**, go to the Lab’s organization page: [https://github.com/gibbons-lab](https://github.com/gibbons-lab)
2. Click **New repository**.
   - **Repository name**: e.g., `2025_lastname_project`.
   - **Do NOT** initialize with a README, `.gitignore`, or license (to avoid merge conflicts).
   - Click **Create repository**.
3. **Copy the SSH clone URL** (it looks like `git@github.com:gibbons-lab/2025_lastname_project.git`).
4. **Add the GitHub repo as a remote** in your local project:
   ```bash
   git remote add origin git@github.com:gibbons-lab/2025_lastname_project.git
   ```
5. **Push your local commits** to GitHub:
   ```bash
   git push -u origin main
   ```

---

🎉 Your project is now version-controlled on **moneta** and synced with the Lab’s GitHub!
