# CS50 AI Project Setup & Submission Guide

## Complete Setup Process for CS50 Projects

### 1. Initial System Setup (One-time only)

#### Install Homebrew (if not installed)
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### Install Git
```bash
brew install git
```

#### Install Python Version Manager (pyenv)
```bash
brew install pyenv
```

#### Install Python 3.6 (Required for CS50 tools compatibility)
```bash
pyenv install 3.6.15
```

### 2. Project Environment Setup

#### Set Python Version for Project
```bash
cd /path/to/your/project
pyenv local 3.6.15
python --version  # Should show Python 3.6.15
```

#### Install CS50 Tools (Compatible versions)
```bash
pip install --upgrade pip
pip install check50==3.1.1 submit50==3.0.3 lib50==2.0.9 style50==2.7.5
```

#### Install Additional Dependencies
```bash
pip install importlib-resources  # For Python 3.6 compatibility
brew install libmagic  # Required for style50
```

### 3. GitHub Authentication Setup

#### Create Personal Access Token
1. Go to GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Set name: "CS50 Projects"
4. Select "repo" scope (full control of private repositories)
5. Set expiration (recommend 90+ days)
6. Copy token immediately (you won't see it again!)

#### Enable CS50 Submission
1. Visit https://submit.cs50.io
2. Sign in with GitHub account
3. Authorize CS50 and enable check50/submit50

### 4. Project Development Workflow

#### Test Your Code Locally
```bash
# Run local tests (no authentication needed)
check50 --local ai50/projects/2024/x/PROJECTNAME

# Check code style
style50 filename.py
```

#### Validate Implementation
```bash
# Run online tests (requires authentication)
check50 ai50/projects/2024/x/PROJECTNAME
```

### 5. Submission Methods

#### Method 1: Using submit50 (Preferred)
```bash
submit50 ai50/projects/2024/x/PROJECTNAME
```

#### Method 2: Direct Git Submission (If submit50 fails)
```bash
# Initialize git repository
git init

# Add your files (only the ones you modified)
git add your_main_file.py other_required_files.py

# Commit changes
git commit -m "CS50 Project: PROJECTNAME"

# Create required branch
git checkout -b ai50/projects/2024/x/PROJECTNAME

# Add CS50 submission remote
git remote add me50 https://YOUR_TOKEN@github.com/me50/YOUR_USERNAME.git

# Push to submission system
git push me50 ai50/projects/2024/x/PROJECTNAME
```

### 6. Troubleshooting Common Issues

#### Authentication Problems
- Clear cached credentials: `check50 --logout`
- Use personal access token instead of password
- Ensure token has "repo" scope

#### Python Version Issues
- Always use Python 3.6.15 for CS50 tools
- Check version: `python --version`
- Set local version: `pyenv local 3.6.15`

#### Package Compatibility
- Use exact versions: check50==3.1.1, submit50==3.0.3, lib50==2.0.9
- Install importlib-resources for Python 3.6 compatibility
- Install libmagic via Homebrew for style50

#### Submission Failures
- Try git method if submit50 doesn't work
- Ensure you're on correct branch: `ai50/projects/2024/x/PROJECTNAME`
- Only submit files you're supposed to modify
- Don't include data directories (large/, small/, etc.)

### 7. Project Structure Template

```
project-name/
├── main_file.py          # Your implementation
├── util.py              # Usually provided
├── data_folder/         # Don't submit these
├── requirements.txt     # Optional
└── README.md           # Optional
```

### 8. Quality Checklist Before Submission

- [ ] Code passes all local tests: `check50 --local`
- [ ] Code passes online tests: `check50`
- [ ] Code follows style guidelines: `style50`
- [ ] Only modified required files
- [ ] No hardcoded paths or personal information
- [ ] Code is well-commented and readable

### 9. Degrees Project Specific Notes

#### Key Implementation Details
- Use BFS (breadth-first search) with QueueFrontier
- Return list of (movie_id, person_id) tuples
- Return None if no path exists
- Return [] if source == target
- Use explored set to prevent cycles

#### Test Cases Covered
1. File exists and imports correctly
2. Finds path of length 1 (direct connection)
3. Identifies when no path exists
4. Finds path of length 2
5. Finds path of length 4
6. Handles same person (length 0)

### 10. Post-Submission

#### Check Results
- Visit https://cs50.me/cs50ai
- Results typically appear within 5 minutes
- Green checkmarks = passed tests

#### Security Cleanup
- Revoke GitHub tokens after use
- Don't share tokens in public forums
- Create new tokens for each project if needed

### 11. Environment Variables (Alternative Auth Method)

```bash
# If needed for automation
export CS50_USERNAME="your_github_username"
export CS50_PASSWORD="your_personal_access_token"
```

### 12. Useful Commands Reference

```bash
# Check Python version
python --version

# List installed packages
pip list

# Check git status
git status

# View git log
git log --oneline

# Check current branch
git branch

# View remote repositories
git remote -v
```

### 13. Project-Specific Adaptations

For each new project:
1. Replace `PROJECTNAME` with actual project name
2. Modify file names in git commands
3. Adjust any project-specific requirements
4. Update test commands as needed

### 14. Success Indicators

- ✅ All check50 tests pass (green checkmarks)
- ✅ style50 shows "Looks good!"
- ✅ Git push succeeds without errors
- ✅ Results appear on cs50.me within 5 minutes

---

## Quick Reference Commands

```bash
# Setup (once per project)
pyenv local 3.6.15
pip install check50==3.1.1 submit50==3.0.3 lib50==2.0.9 style50==2.7.5

# Test
check50 --local ai50/projects/2024/x/PROJECTNAME
style50 filename.py

# Submit
submit50 ai50/projects/2024/x/PROJECTNAME

# Alternative submit via git
git init
git add filename.py
git commit -m "Project submission"
git checkout -b ai50/projects/2024/x/PROJECTNAME
git remote add me50 https://TOKEN@github.com/me50/USERNAME.git
git push me50 ai50/projects/2024/x/PROJECTNAME
```

---

## Remember: Security First!
- Never share personal access tokens publicly
- Revoke tokens after each project or course completion
- Use environment variables or secure storage for automation

Good luck with your future CS50 projects! 🎓
