## I. Grabing A Feature 🤔
1. Assign yourself a feature. Points are designated by orange labels.


2. Move the card to the `In Progress` column

3. Copy `Feature:...` and `Scenario:...` headings, along with any relevant `When`/`Then`  rules for the repository

4. Create and checkout feature branch with the same name as the title of the feature card
```
$ git checkout -b Signup-and-Login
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

1. Push: When you are ready to submit make the last push msg reference the issue number with a keyword: `closes #1`
```
$ msg=closes #1' yarn push
```

2. Submit: `yarn submit` this creates a pull request with a body that has the same name as the commit message
```
body='closes #1' yarn submit
```

3. Watch your progress and payment
  - :)

  - :(

4.  Delete the feature branch
```
 $ git branch -D my-feature-branch
 $ git push origin --delete my-feature-branch
```
