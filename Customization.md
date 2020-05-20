## TBD

### Audio Only Pipelines

To extend Amplify Video to support audio only inputs two changes need to be made to the resource.
* The MediaConvert Job Template needs to be changed to support audio files.
* The S3 input bucket events need to be changed to support common audio files (.mov, .mp3, etc.)

Let's start with initializing an project folder. Run the following commands and run through the amplify prompts.
* `mkdir audiotest`
* `cd audiotest`
* `amplify init`
![architecture](./images/add_input.png)
