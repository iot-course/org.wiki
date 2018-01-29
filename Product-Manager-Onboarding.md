- BDD Template

```feature
Feature: <insert simple feature verb statement, such as, 'On Boarding',  'Purchasing', 'Upgrading Account

  Scenario: User is <insert: 'unregistered', 'registered', 'logged in', 'logged out', 'upgraded to'> and  

    # repeat this block for every interaction on the mockup
    When user <insert: 'presses', 'types', 'swipes', 'hovers'> ...
    Then user <insert: 'sees', 'hears', 'senses vibration'>...
    # use only for redirection and/or to display a custom error ui
    When the user does NOT get result.
    Then user <insert: 'sees', 'hears', 'senses vibration'>...


    # next interaction
    When user <insert: 'presses', 'types", 'swipes', 'hovers'> ...
    ...      
```
