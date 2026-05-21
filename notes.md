# Git and GitHub Study Notes

## What is Version Control?
Version control is a system that records changes to files over time. It allows you to:
- Track who made changes and when
- Revert files back to previous states
- Compare different versions
- Collaborate with others without conflicts

## Git Basics

### Initializing a Repository
```bash
git init
```
Starts a new Git repository in the current directory.

### Checking Status
```bash
git status
```
Shows the current state of your working directory and staging area.

### Adding Files
```bash
git add filename
git add .
```
Stages files for commit. The dot adds all changes.

### Committing Changes
```bash
git commit -m "descriptive message"
```
Saves staged changes to the repository history.

### Viewing History
```bash
git log
git log --oneline
```
Shows commit history with details.

## GitHub Workflow

### Cloning a Repository
```bash
git clone https://github.com/username/repo.git
```
Downloads a remote repository to your local machine.

### Pushing Changes
```bash
git push origin main
```
Uploads local commits to GitHub.

### Pulling Changes
```bash
git pull origin main
```
Downloads and merges remote changes to your local repository.

## Branching

### Creating a Branch
```bash
git branch feature-name
```
Creates a new branch.

### Switching Branches
```bash
git checkout feature-name
git checkout -b feature-name
```
Switches to an existing branch. The -b flag creates and switches.

### Merging Branches
```bash
git merge feature-name
```
Merges a branch into the current branch.

## Pull Requests

Pull requests (PRs) allow you to propose changes to a repository:
1. Create a feature branch
2. Make your changes
3. Push the branch to GitHub
4. Open a pull request
5. Request review and feedback
6. Merge the PR after approval

## Best Practices

### Commit Messages
- Use present tense ("Add feature" not "Added feature")
- Be specific and descriptive
- Keep messages under 50 characters for the first line
- Add detailed explanation if needed

### Branch Naming
- Use descriptive names: `feature/add-login`, `bugfix/fix-error`
- Use kebab-case (hyphens between words)
- Keep branches focused on single tasks

### Collaboration
- Pull frequently to avoid conflicts
- Review code before merging
- Use clear PR descriptions
- Delete merged branches

## Common Commands Reference

| Command | Purpose |
|---------|---------|
| `git init` | Initialize new repository |
| `git clone` | Copy repository from remote |
| `git status` | Check working directory status |
| `git add` | Stage files for commit |
| `git commit` | Save staged changes |
| `git push` | Upload to remote |
| `git pull` | Download from remote |
| `git branch` | Manage branches |
| `git checkout` | Switch branches |
| `git merge` | Combine branches |
| `git log` | View history |

## Troubleshooting

### Undo Changes
```bash
git checkout -- filename
```
Discards local changes to a file.

### Undo Last Commit
```bash
git reset --soft HEAD~1
```
Keeps changes but removes commit.

### View Remote
```bash
git remote -v
```
Shows configured remote repositories.

## Beginner Checklist

### First Steps
- [ ] Install Git on your computer
- [ ] Configure your name and email
- [ ] Create a GitHub account
- [ ] Practice basic commands in a test repository
- [ ] Make your first commit with a clear message

### Daily Workflow
- [ ] Pull latest changes before starting work
- [ ] Create a new branch for your feature
- [ ] Make small, focused commits
- [ ] Push your branch regularly
- [ ] Create a pull request when ready
- [ ] Merge after review
- [ ] Delete your feature branch
