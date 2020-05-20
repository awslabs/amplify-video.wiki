## Usage

To use this plugin you just need to configure a project using `amplify init`.

Note: If you aren't developing a mobile or web app then it doesn't matter what language you choose.

### amplify video add

Command to configure the params for setting up a Video resource. The resource can be either for Live Streaming or Video-on-Demand. 

Run `amplify video push` or `amplify push` to create the resources in the cloud.

### amplify video update

Command to update your params for your video setup.

### amplify video start

Command to start your video stream. This only works with Live Streaming resources.

### amplify video stop

Command to stop your video stream. This only works with Live Streaming resources.

### amplify video setup

Command to repush the CloudFormation dependancies to the S3.

### amplify video push

Command to push a specific video project.

### amplify video get-info

Command to return the CloudFormation outputs.

### amplify video setup-obs

Create and import a pre-configured profile into [OBS](https://obsproject.com/) for Live Streaming into your Video resource. This only works with Live Streaming resources.

### amplify video remove

Command to remove a project that you have made. 

To remove from the cloud you must run `amplify video push` or `amplify push`

