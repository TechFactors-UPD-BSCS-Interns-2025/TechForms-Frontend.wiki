> Nav

- [[How to Gracefully Git Locally]]
   - `$ git add and commit (on branch)`



### Things to routinely do

- Fetch Changes From Remote Repo
  - For VS Code automation, you may use the setting `git.autofetch` to enable automatic routine fetch ([Source](https://stackoverflow.com/questions/46600136/how-to-do-a-git-fetch-in-vscode#comment84047682_46710423)) 
- Merge Changes From Remote Main (To ensure your code still works)
  - `$ git switch main`
  - `$ git pull`
    - Fetches And Merges changes from remote main
  - `$ git switch <your-local-branch>`
  - `$ git merge main`
     - Translation: "Hey git, merge main's changes into my local branch"

### How to get your changes to main?

1. Merge Changes From Remote Main as outlined above
2. Ensure you're now on your local branch
3. `$ git push`
    - Translation: Push your local changes to your connected remote branch
4. Go to our [remote Github repo](github.com/Elle-121/TechForms) and create a Pull Request
5. Name the pull request along the lines of [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
    - Though feel free to go against the grain.
    - Just try to be descriptive in the Title what the big picture changes you are making. Ideally your individual commits will tell the story of your changes.
      - No need to go all out in the description field box.
    - Personal note: I think the above guide is better for these PR merges but not for individual local commits.
6. Request Code Review from others


### Glossary

- Push
- Merge
- PR
- Pull
  - You may want to look into `git pull --all`
- Remote/Origin
- Local
- Branch
- 

### Theory of Git


- Pull Requests (PR)
  - If you have an existing PR in Github, you can still you push new changes to your remote branch and it will reflect in the PR.
     - This is relevant when changes are requested for your PR. This **prevents the need to delete and start a new PR**
