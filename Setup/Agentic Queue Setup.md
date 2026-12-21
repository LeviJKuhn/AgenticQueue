- Vault is under "C:\Users\LeviJKuhn\Documents\ImportantFilesLocal\AgenticQueue"
- Created Vault by saying new Vault and choosing the Obsidian folder
- Turn on community plugins
	- Installed and enabled: 
		- Dataview
		- Quick Add
		- Plugin Update Tracker
		- Metadata Menu
		- Tasks
		- Git
- Backlinks
	- Turned on show backlinks at the bottom of notes
- File Recovery
	- Changed History Length to 5000
- Adding it under GIT source control
	- Open a shell at the directory of the vault ("C:\Users\LeviJKuhn\Documents\ImportantFilesLocal\AgenticQueue")
	- git init
	- Create .gitignore
```
# OS junk
.DS_Store
Thumbs.db

# Obsidian device-specific or transient files
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/appearance.json
.obsidian/app.json
.obsidian/cache/
.obsidian/plugins/obsidian-git/*-log.json

# Obsidian trash (if enabled)
.obsidian/trash/
.trash/

# Optional: if you want plugin *code* but not their caches, keep plugins/ and remove cache lines above.
# Keep snippets, themes, and plugin configs versioned:
# (snippets/, themes/, plugins/*/data.json are useful to sync settings)
```

- Added .gitattributes
```
*.md text eol=lf
*.css text eol=lf
*.json text eol=lf

# If you store big media, consider Git LFS:
# *.png filter=lfs diff=lfs merge=lfs -text
# *.jpg filter=lfs diff=lfs merge=lfs -text
# *.mp4 filter=lfs diff=lfs merge=lfs -text
```
- Created repository on Github
	- Log in to github
	- Create new repository
	- Repository name: AgenticQueue
- Adding it under GIT source control (continued)
	- git config --global core.longpaths true
	- git add .
	- git commit -m "Initialize Obsidian vault"
	- git remote add origin https://github.com/LeviJKuhn/AgenticQueue
	- git push -u origin master
- GIT Obsidian Plug In
    - Settings → Community plugins → install Git.
    - Configure:
        - Auto commit-and-sync interval (minutes): 5
        - Auto commit-and-sync after stopping file edits: Enable
            - Commit message on auto commit-and-sync: `vault: {{date}}`.
            - Pull on startup: Enabled
- 