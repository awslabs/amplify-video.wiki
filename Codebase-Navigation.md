## Understanding the codebase

The following is a description of the Amplify Video project structure.

### Root

`./index.js`

Contains the callback functions for amplify for pre/post push.

`./amplify-plugin.json`

Contains all supported plugin commands

### Provider Utilities and CloudFormation

`./provider-utils/supported-services.json`

Defines workflows that are supported by amplify video. Required files are:

* `alias` : What shows up in the question
* `serviceWalkthroughFilename` : What asks the questions for that specific service
* `cfnFilename` : The root template for the service
* `stackFolder` : Contains supporting templates for the service
* `defaultValuesFilename` : Contains default answers to the questions asked in `serviceWalkthroughFilename`
* `provider` : Define what provider you want to use. This maps to the containing folder for the rest of the files. (Right now the Amplify CLI only supports CloudFormation)


`./provider-utils/awscloudformation/index.js`

This file takes the info passed from the servicewalkthrough file and executes it. This file shouldn't be changed that often.

`./provider-utils/awscloudformation/utils/`

Contains all functions that are shared between all video services with respect to CloudFormation

`./provider-utils/awscloudformation/service-walkthroughs/`

Contains the service walkthrough file that is defined in the `supported-services.json`. These files prompt the user questions about the Video resource.

`./provider-utils/awscloudformation/obs-templates/`

The template for amplify video livestream to configure OBS

`./provider-utils/awscloudformation/default-values/`

Place your defaults value file here that you defined above in the supported-services.json

`./provider-utils/awscloudformation/cloudformation-templates/`

Place your root template here and your folder for your nested stack. You will notice that the templates that already exist for the root stack are .ejs files. EJS allows us to dynamically compile the CloudFormation to add or remove features and passing parameters generated from the CLI. Any folders inside of the nested stack folder will be zipped up and given the same name in .zip on pre push.

### Commands

`./commands/video.js`

Contains the help view for amplify video. Any new commands should show up here.

`./commands/video/`

Contains all supported commands defined in the amplify-plugin.json

## Manually installing

Manual installation of Amplify Video can be useful for development purposes.

1. Clone this repo onto your local machine
1. Open the terminal and navigate to the repo you just cloned
1. Run this command: 
```
npm install -g
```

### Commit Style

Current version: `Release`

Using Cloudformation to deploy elemental: `False`

Version number meaning: `x.y.z`

`x` is major
`y` is minor
`z` is maintenance

Commit messages must follow:

```
Release vx.y.z
    
Initial plugin to create the elemental resources to host a AWS Video Services

- (Changes in details)

Please note this uses lambda functions to deploy the resources as there is no cloudformation support for elemental yet.
```