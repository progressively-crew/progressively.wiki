In Progressively, when you are finally ready to deploy the feature behind the flag, you have two possibilities to roll it out:

- Using a percentage-based rollout
- Using strategies

Keep in mind that both of them are complimentary and not exclusive.

## Percentage rollout

You can adjust the percentage of your audience that is supposed to see the "true" variant of the feature flag. 0% means that nobody will receive the flag variation, and 100% means that everybody will receive the "true" variant.

To make a percentage rollout, from Progressively root page:

- Select the concerned project
- Select the concerned environment
- Select the concerned flag
- In the "Rollout details" pane, in the "Percentage of the audience", adjust the percentage
- Make sure the flag is activated in the header, or nobody will receive the flag variation

![The activation of a feature flag and an adjustment of the rollout percentage to a certain percentage](https://user-images.githubusercontent.com/3874873/187621665-ff67f2c1-3534-4d07-b790-c7cd2f2731bf.gif)

## Strategies

You can create strategies that will only show the "true" variant of the flag to people matching at least one of them. For example, it's possible to create a strategy that will only show the "true" variant of the flag to people with an email containing "@gmail.com".

To create such a strategy, from the root page:

- Select the concerned project
- Select the concerned environment
- Select the concerned flag
- In the "Rollout details" pane, in the "Strategies", click on "Create a strategy"
- Select "People with a specific field"
- Fill the "Field name" with "email"
- Fill the "Field comparator" with "contains"
- Fill the "Values matching the previous field (one per line)" with "@gmail.com"
- Make sure the flag is activated in the header, or nobody will receive the flag variation

![Creation of a strategy matching a certain URL pattern, activation of the flag, and reducing the percentage of rollout to 0 to demonstrate the strategy matching](https://user-images.githubusercontent.com/3874873/187633699-54e337c4-0a13-4d75-8b65-8797ae788178.gif)
