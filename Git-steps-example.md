## Git steps example

1. Create the repository on GitHub
2. Copy the URL for the repository.
3. `git clone <CLONE-URL>`
4. `cd <REPOSITORY-NAME>`
5. `git status`
6. `git checkout -b <BRANCH-NAME>`
7. `notepad++ NewFile.md`
8. `git add NewFile.md`
9. `git commit -m "Added a new file NewFile.md"`
10. `git status`
11. `git push`
12. Navigate to your Pull Request on GitHub
13. Click Conversation
14. Click the Merge pull request
15. Click Confirm merge
16. Click Delete branch
17. Click Issues and confirm your original issue has been closed
## Update Local Repository
18. `git checkout main`
19. `git pull`
20. `git branch --all`
21. `git branch --merged`
22. `git branch -d <branch-name>`
23. `git branch --all`
24. `git pull --prune`* (configuration option applied: `git config --global fetch.prune true`)

[Viewing Local Project History](https://github.com/omezgithub/omezgithub/wiki/Viewing-Local-Project-History)