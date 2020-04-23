To access Amplify Video created resources within your application, we generate a file that stores environment information that can be easily imported and used. The extension depends on your Amplify project configuration.

For javascript: aws-video-exports.js
For ios, android, or anything else: aws-video-exports.json

This contents of this file depends on the type of Video resource that you've configured. 

## Live Streaming
awsOutputLiveHLS: MediaPackage HLS URL
awsOutputLiveDash: MediaPackageDASH URL
awsOutputLiveMss: MediaPackage Smooth URL
awsOutputLiveCmaf: MediaPackage CMAF URL
awsOutputLiveLL: MediaStore HLS URL

## Video-on-Demand:
awsInputVideo: S3 bucket for content uploads
awsOutputVideo: S3 bucket for content hosting


