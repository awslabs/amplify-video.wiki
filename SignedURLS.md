# SignedURLs

We now support the AWS best practice concerning the creation of signed URLs:
[Choosing between trusted key groups (recommended) and AWS accounts](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html#choosing-key-groups-or-AWS-accounts)

## Why using signed URLs ?

Signed URLs are used to protect the access on ressources (on an S3 bucket for example). Using the best practice enable us to sign URLs without having to create a private/public key pair with a root AWS account.

## Behind the scene

When choosing the production environment option when setting up VOD, the CLI will create a private/public key pair (.pem file). The Private key will be stored with AWS Secrets Manager and the Public key will be added to the CloudFormation template.


## How URLs are signed ?

When creating a signed URL, we create a [Policy statement](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-creating-signed-url-custom-policy.html#private-content-custom-policy-statement) that controls the access that a signed URL grants to a user; the [Signature](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-creating-signed-url-custom-policy.html#private-content-custom-policy-creating-signature), a hashed, signed, and base64-encoded version of the JSON policy statement that uses the create Policy and the [Key-Pair-ID](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html), this public key must belong to a key group that is a trusted signer in the distribution

## Creating a signed URL

### Step 1 - Creating and Retrieving the key to/from Secrets Manager
As a part of Amplify push, a keypair is created an uploaded to AWS Secrets Manager. This can be verified by going to the AWS Console and clicking on Secrets Manager. The secret name is in the format `<amplifyprojectName>-<environment>-pem-<randomSetOfAlphaNumericLetters>`. For example - `myvodstreams-prod-pem-2phddnbg`

Note the secret name as it’ll be needed later. 

In order to retrieve the key, the user will need to connect to AWS Secrets Manager and retrieve the key. 

```python

def get_secret():

    secret_name = <name of your secret>
    region_name = <region>

    # Create a Secrets Manager client
    session = boto3.session.Session(profile_name='amplify2')
    client = session.client(
        service_name='secretsmanager',
        region_name=region_name
    )


    # In this sample we only handle the specific exceptions for the 'GetSecretValue' API.
    # See https://docs.aws.amazon.com/secretsmanager/latest/apireference/API_GetSecretValue.html
    # We rethrow the exception by default.


    try:
        get_secret_value_response = client.get_secret_value(
            SecretId=secret_name
        )
        
    except ClientError as e:
        print(e.response)
    
    else:
        if 'SecretString' in get_secret_value_response:
            secret = get_secret_value_response['SecretString']
        else:
            decoded_binary_secret = base64.b64decode(get_secret_value_response['SecretBinary'] + b'===')

    return get_secret_value_response['SecretBinary']
```


The sample python code snippet above connects to AWS using the credentials that are stored in the credentials file and retrieves the key. Note that the credentials need to have permission to access secret manager

### Step 2 - Generate the URL
The code snippet below generates the signed URL for accessing the content. The url is the URL of the content for which a signed URL is being generated.  Note that the domain of the URL is the cloudfront domain, which can be found on the console at AWS Cloudfront → Distributions. The location of the file is the path on the S3 bucket 

The Cloudfront Distribution is associated with a Key-Pair ID which is used to reference the key being used. This value can be found on the AWS console at AWS Cloudfront → Public keys where there is an ID associated with the secrets name (value from the prior step).

```python
url = "https://domain/dir1/dir2/file.mp4"
tokenExpiresAtEpochTime =1619046278
keypPairId = #Key-Pair-ID

def rsa_signer(message):
        private_key = serialization.load_pem_private_key(
            get_secret(),
            password=None,
            backend=default_backend())
        
        return private_key.sign(message, padding.PKCS1v15(), hashes.SHA1())

cf_signer = CloudFrontSigner(keypPairId, rsa_signer)


policyStatementJson = {
    "Statement": [
        {
            "Resource": url, 
            "Condition": {
                "DateLessThan": {
                    "AWS:EpochTime": tokenExpiresAtEpochTime
                }
            }
        }
    ]
}

signed_url = cf_signer.generate_presigned_url(url, policy=json.dumps(policyStatementJson))

#signed_url = cf_signer.generate_presigned_url(url, date_less_than=datetime(2021, 12, 12))

print(signed_url)

```

Note that sample code is also available in the repository at https://github.com/awslabs/amplify-video/blob/master/provider-utils/awscloudformation/cloudformation-templates/vod-helpers/LambdaFunctions/CloudFrontTokenGen/index.js 

The code above uses a custom policy, which can be configured to restrict by IP and create tokens which are valid for a time interval, however there are canned policies also available and the commented out signed_url line of code can be used for that use-case

# Sources

- https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-creating-signed-url-custom-policy.html
- https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-trusted-signers.html#choosing-key-groups-or-AWS-accounts
