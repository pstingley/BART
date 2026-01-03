# BART

**Author:** Patrick Stingley

## Overview

**BART** is a utility script designed to automate the creation of a GitHub repository from an existing folder. It streamlines the process of initializing a local git repository, handling large files, generating a professional `README.md` (using OpenAI), and creating or linking to a GitHub repo via the GitHub CLI.

---

## What Does BART Do?

- **Checks Environment:**  
  Ensures that both the [GitHub CLI (`gh`)](https://cli.github.com) and the [OpenAI Python package](https://pypi.org/project/openai/) are installed, and that the user is authenticated with GitHub.

- **Handles Large Files:**  
  Warns if files over 50MB are present and automatically adds files over 100MB (and their containing directories) to `.gitignore` to avoid git push failures.

- **Generates Project README:**  
  Uses OpenAI's models to produce a concise, professional `README.md` summarizing the repo and its Python files.

- **Git Initialization & Commit:**  
  Initializes a git repository if needed, adds all files, makes an initial commit, and switches the default branch to `main`.

- **Creates or Links GitHub Repo:**  
  Checks if a remote repo exists under your account and either links to it or creates a new one (public/private per your choice).

- **Pushes to GitHub:**  
  Pushes the initial commit to the new or existing GitHub repository.

---

## Simple Explanation

BART automates the typical manual steps of setting up a GitHub repository from a folder:  
checking your environment, prepping files, creating the repo (locally and on GitHub), generating a `README.md`, and pushing everything online.

---

## Usage Idea

Use BART any time you have a new project folder you want to quickly and professionally publish on GitHub, ensuring you don't forget standard best practices like ignoring huge files and including a quality `README.md`.

**To use:**
1. Place `create_github_repo.py` in your project folder.
2. Run it with `python create_github_repo.py`.
3. Follow interactive prompts (repo name, visibility, etc.).
4. Upon completion, your project is pushed and published to GitHub with a generated README.

---

## Summary of Files

### create_github_repo.py

```python
# Main script file. Features:
# - Checks for/installs `openai` Python package
# - Checks for GitHub CLI installation & authentication
# - Scans for large files, auto-generates .gitignore entries for files >=100MB
# - Reads Python files to inform README generation
# - Uses OpenAI to write a README.md summarizing the repo's purpose and files
# - Initializes local git repo if absent, sets up default branch
# - Adds, commits, and pushes code to a new/existing GitHub repo
# - Interactive prompts guide repo naming and public/private selection
```

---

## Requirements

- Python 3.x
- [GitHub CLI (`gh`)](https://cli.github.com/) installed and authenticated
- [openai Python package](https://pypi.org/project/openai/) (auto-installed if absent)
- An [OpenAI API Key](https://platform.openai.com/) (ensure your environment is set up for API access)

---

## Notes

- Files ≥100MB are ignored for commit due to [GitHub's file limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).
- The script requests a repo name and asks if it should be public (default is private).
- Currently assumes you want the repo under the `pstingley` account (modify the username in the script if needed).
- README generation uses OpenAI GPT-4; ensure you have API access enabled.

---

## License

MIT License

---

## Author

Patrick Stingley  
[github.com/pstingley](https://github.com/pstingley)

---

**Happy Publishing!** 🚀