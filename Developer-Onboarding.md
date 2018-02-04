## I. Grabing A Feature 🤔
1. Assign yourself a feature. Points are designated by orange labels.

  ![](https://i.gyazo.com/45a66ad4a84ddd7884b7f1367bef770b.gif)

2. Move the card to the `In Progress` column

    ![](https://i.gyazo.com/ea2a2a3aa37ecadd2f1d83e6e3adc8c3.gif)

3. Copy `Feature:...` and `Scenario:...` headings, along with any relevant `When`/`Then`  rules for the repository

4. Create and checkout feature branch
```
$ git checkout -b my-new-feature-branch master
```

## II. Using Gherkin/Jest 🥒

1. Create a `.feature` file in `./tests` repo and paste the feature info

2. Write code for passing tests


## III. Using Figma (frontend only) 🎨

> *add info here about hotspots and css*

## IV. Documenting Your Code ✏️
### Documenting a Component:
  - generate markdown
  - add it to storybook
### Documenting a Lambda:
  - generate markdown
  - test on graphiql
  - make sure its updated on cloudcraft
## V. Submitting A Feature 🚀

1. Push
```
$ git push origin my-new-feature-branch
```

2. Merge
```
$ git checkout master
$ git pull origin master
$ git merge --no-ff my-feature-branch
```

3. Delete
```
 $ git branch -D my-feature-branch
 $ git push origin --delete my-feature-branch
```

4. Close issue and it will automatically move it to the `Done` column on the kanban board

  ![](https://i.gyazo.com/9e9635db0aee20a2cf664290f3a3b64b.gif)
