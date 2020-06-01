### Q: Why do my resources fail to deploy? </summary>
<details>
<summary>Answer</summary>
<br>

* Check to make sure your account has proper permissions to deploy these CloudFormation templates. See [this]() example IAM role to make sure you have proper permissions.
* Make sure your account is in good standing. MediaLive and MediaPackage can't be spun up in new accounts and accounts that are not in good standing with AWS. This error will show up in the CloudFormation as you don't have the proper limits for this account.
* Run `amplify video build` to try to re-build your resources and then run `amplify push` again.
* If all these dont fix it, cut an ticket to the repo with your amplify video version `amplify video -v`, any relevant CloudFormation logs and CloudWatch logs (if the resource deployed is MediaLive, MediaPackage, MediaStore).
</details>
