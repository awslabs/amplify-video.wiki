## Video Resource

The Video resource implements two types of endpoints for consuming streaming media within your application - Live and Video-on-Demand (VOD). It provides the infrastructure necessary to ingest, store, process, and deliver content over Apple HLS protocol using AWS services.

## Live

The Live Streaming type will provide different origin architectures based on the configuration selected through the prompts. This is because there is a trade-off to be made with respect to latency and features. Essentially, if you need the lowest possible latency, MediaStore is a better choice. If you need advanced packaging features like filtering, multi-drm, and live-to-vod recordings, MediaPackage is necessary. This flexibility allows Amplify Video to compose the appropriate solution without too much input from the user.

Live Encoder -> MediaLive -> MediaStore and/or MediaPackage <-> CloudFront <-> Application


## Video-on-Demand

The Video-on-Demand has a bit more going on under the hood. This type provides both a "video plane" (similar to Live Streaming) and a "content management plane" necessary to index, authorize, and serve the content and associated metadata. 

This resource type is dependent on the Amplify Auth and API Categories. API is (optionally) used to host our content management API and Auth allows us to control what content users can access.


### Video Plane
Source File -> S3 -> Lambda -> MediaConvert -> S3 <-> CloudFront <-> Application

### Content Management Plane
DynamoDB <-> Lambda Resolver <-> Appsync & <-> CloudFront <-> Application
