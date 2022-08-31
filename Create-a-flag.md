In Progressively, there are three distinct entities to be aware of:

- Projects
- Environments
- Feature flags

## Projects

A project is a top-level entity that exists in Progressively. They generally correspond to the website or web application you are actually building and on which you want to use feature flags.

## Environments

Environments are children of Projects. They generally correspond to your testing environment, production environment, etc... You can have as many of them as you want.

It's also this entity that owns the client key that allows your application to communicate with Progressively.

## Feature flags

It's the core of Progressively. They allow showing (or hiding) functionalities or pieces of the UI using criteria.

## Creating a feature flag

To create a feature flag, you have to

- Select the concerned Project
- Select the concerned Environment
- Click on the "Create a feature flag" button
- Fill in the information that is asked
- Press the "Create the feature flag" button

![Creation of a feature flag in the dashboard of Progressively](https://user-images.githubusercontent.com/3874873/187617321-4f03d443-6359-4a26-ad1d-28f7fdfc52ad.gif)

