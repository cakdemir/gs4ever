# Set your generated PAT as an environment variable.
# WARNING: This token is only stored for the current terminal session.
# For permanent storage, use a credential manager (recommended).
export GITHUB_TOKEN="<PASTE_YOUR_GENERATED_TOKEN_HERE>"

# 1. Initialize a new repository for testing
mkdir test_repo_commit
cd test_repo_commit
git init
echo "# Test Project" > README.md
git add README.md
git commit -m "Initial commit using PAT demo"

# 2. Add remote origin (replace your-username/repo-name)
# Git will automatically use the GITHUB_TOKEN environment variable for authentication
# when you push to a remote using the HTTPS URL format:
# https://<GITHUB_TOKEN>@[github.com/your-username/repo-name.git](https://github.com/your-username/repo-name.git)
# OR, more simply, just use the standard HTTPS URL if your Git Credential Manager
# is configured to use GITHUB_TOKEN:
git remote add origin [https://github.com/your-username/your-repository-name.git](https://github.com/your-username/your-repository-name.git)

# 3. Push using the PAT for authentication
# Git uses the token instead of asking for your password.
git push -u origin main

# Cleanup (optional)
unset GITHUB_TOKEN
