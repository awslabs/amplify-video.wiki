## Customizations

This wiki page details how to customize the Amplify Video codebase in order to support workflows outside of the plug-in's scope.

### Audio Only Pipelines

To extend Amplify Video to support audio only inputs two changes need to be made to the resource.
1. The MediaConvert Job Template used by Amplify Video for transcoding media files needs to be changed to support audio files. In this walkthrough you will be creating a new Audio job template.
1. The S3 input bucket events need to be updated to support common audio files (.mov, .mp3, etc.)

1.Let's start with initializing an project folder. Run the following commands and run through the amplify prompts to set up a basic amplify video project.
1. `mkdir audiotest`
1. `cd audiotest`
1. `amplify init`
1. `amplify video add` -- remember to select the Video on Demand option.

Next, open a browser window and head to the MediaConvert page and select **Job Templates**
![architecture](./images/create_template_button.png)

Next, supply a Name and Description. You should then select the  **Add** button in the Input section on the left hand side.
![architecture](./images/add_input.png)

You'll see on the left there is a single Input named "Input 1". Make sure it is selected. Your first step will be to remove the Video Selector since this pipeline will not be processing video assets.

![architecture](./images/remove_video_selector.png)

Next you should click the **Add** button for "Output Groups" and select the **Apple HLS** radio button.

Now that you have an Output scroll down to the very bottom and provide a name modifier such as "_audio".
![architecture](./images/name_modifier.png)

Then select "Output 1" on the left hand menu. Similarly to the previous steps, you need to remove the video output.
![architecture](./images/remove_output.png)

For an optional optimization, you can select **Settings** under "Job settings". Here you can manage which Queue your pipeline will use to process media as well as manage acceleration settings. 

Once the video out has been removed and settings configured as you need them, you need to view the json for the Job so that you can copy it to our project. Copy the entire JSON document to your clipboard and click out of the job settings popover.

Our last step in the console is to click the orange **Create** button to save the job template for further use.

Now you need to open our project in an IDE to edit some code and paste the JSON document.

From your project's root folder, navigate to `./amplify/video/project_name/mediaconvert-job-temp.json` and replace the json in this file with the template you copied earlier and save the file. Now when you push this resource, Amplify Video will configure the back end to use this json for the MediaConvert encoding job.

Your last step is to modify the input s3 Bucket events to support audio only file types.

Navigate to
 ```
./amplify/backend/video/project_name/vod-helpers/LambdaFunctions/SetupTriggerLambda/index.js
``` 

On line 123 you will see the Lambda Function code that creates the S3 input bucket notifications. Amplify Video is going to deploy to your AWS account when you run the final push command..  

```javascript
function createInputNotifications(config)
```

You will see that the events are created with a filter on the postfix of object put into this bucket. All you need to do is change this postfix to the file type you wish to support.

```javascript
        {
          Events: ['s3:ObjectCreated:*'],
          LambdaFunctionArn: config.IngestArn,
          Filter: {
            Key: {
              FilterRules: [{
                Name: 'suffix',
                Value: '.mp3',
              }],
            },
          },
        }
```

Go ahead and save the file and return your terminal to the root of the project directory (where you ran `amplify init`).

Run `amplify push` to push your customized resource to AWS! 

As always, you can test your deployment by uploading an audio file with the file type which you specified in the event to the Input S3 bucket.


### Adding Thumbnails to the Job Template

**If this is your first time using Amplify Video**

Proceed with the following steps to launch your first Amplify Video resource. 

1. `mkdir thumbtest`
1. `cd thumbtest`
1. `amplify init`
1. `amplify video add` -- remember to select the video on demand option
    * When configuring the video resource, note down the name of the job template you select.

1. `amplify push` 

**If you have an existing video resource**
Figure out which job template your resource is using. If you don't remember you can go to the inputWatcher lambda function. Scroll down to the environment variables section and take a look at ARN_TEMPLATE. The value will be the name of the template that this resource is configured to use.
__________

Now that you have either set up a resource or had one previously deployed, now we have to add an output for Frame Capture to JPEG.

Open the browser and hop into the aws console and navigate to the Elemental MediaConvert Service. On the left hand side select **Job Templates**.

Then find the job template which your resource was configured with. Most likely something similar to`Amplify_Video_Ott_Ts_Hls_Ts_Avc_aac`.

Click on the name of the Amplify template to open the Job Details page.

Then at the very top of the screen you will see an **Update** button. Select it to begin altering the template.

Next we  need to customize the template to create thumbnails from frame capture. You can follow the process from this [blog post](https://aws.amazon.com/blogs/media/create-a-poster-frame-and-thumbnail-images-for-videos-using-aws-elemental-mediaconvert/) or continue onwards.

Click **Add** button under **Output groups** in the left menu bar, select **File group** option and click the **Select** button. Configure your **Custom group name**, **Destination**, **Name modifier**, and **Extension** for **Outputs**.

For **Destination** supply the name of the S3 output bucket that Amplify Video created. You can do something like `s3://myoutputbucket/thumbnails/`.

Next click **Output 1**, which leads you to Output settings as shown below.

To create frame capture, select No Container in Container dropdown box, and select Frame Capture to JPEG in Video codec dropdown box. The most important parameters are entered in the Framerate text field.

Here you’ll need to do some quick math to calculate what to use in the second Framerate field. The first text field in Framerate is still your video’s framerate – which is 30 in my example.

To calculate the second number, start with the duration. The video clip used in my example is a 5-minute video clip, which is a duration of 300 seconds (5 mins * 60 seconds). Next calculate the total frames in the video by multiplying this duration (in seconds) by the framerate (300 seconds * 30 FPS). This gives us 9,000 total frames. For thumbnail images distributed evenly throughout the video, use the total number of frames divided by the number of thumbnails required (we’ll use 10 in my example), so this calculation (9,000 / 10) gives us the value 900. So we can now enter 900 into the second text field in **Framerate** as shown below.
![architecture](https://d2908q01vomqb2.cloudfront.net/fb644351560d8296fe6da332236b1f8d61b2828a/2018/10/05/MC03.png)

**Tip:** This configuration can be read as “capture a frame to a JPEG file every 900 frames, with video framerate of 30 FPS, for a maximum of 10 captured images”.

When the job finishes, here are all the frame captures in your S3 bucket:

![ar](https://d2908q01vomqb2.cloudfront.net/fb644351560d8296fe6da332236b1f8d61b2828a/2018/10/05/MC04-1.png)
### Want to add your own templates to Amplify Video?

If you are on a Unix machine and you installed amplify video with NPM using the -g global flag, you can place you own custom templates here: `
/usr/local/lib/node_modules/amplify-category-video/provider-utils/awscloudformation/templates/my_custom_template.json
`

Windows XP - `%USERPROFILE%\AppData\npm\node_modules\amplify-category-video\provider-utils\awscloudformation\templates\my_custom_template.json`
Windows 7, 8 and 10 - `%USERPROFILE%\AppData\Roaming\npm\node_modules\amplify-category-video\provider-utils\awscloudformation\templates\my_custom_template.json`
