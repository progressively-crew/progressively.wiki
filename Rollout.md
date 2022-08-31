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

![Creation of a strategy matching a certain URL pattern, activation of the flag, and reducing the percentage of rollout to 0 to demonstrate the strategy matching](https://user-images.githubusercontent.com/3874873/187633699-54e337c4-0a13-4d75-8b65-8797ae788178.gif)
