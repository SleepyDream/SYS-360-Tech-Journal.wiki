* Go to the [AWS Academy](https://awsacademy.instructure.com) canvas page and use the login for that page (NOT YOUR CHAMPLAIN LOGIN)
* AWS Academy Cloud Foundations -> Modules -> Sandbox
* `aws sts get-caller-identty` returns the account ID, userID with the name attached, and the ARN (Amazon Resource Number)
* sts is the Security Token Service to give limited time access to AWS resources
* Click the AWS button in the top left to get to the AWS Console Home
* EC2 is the virtual server service for AWS
* Search for EC2, then instances, then launch instance to configure a server
* To access it, download the ssh key from the Vocareum (The sandbox page) tab from Details -> AWS -> Download PEM (PPK is for Putty)
* To SSH into the instance, use `ssh -i <keyname>.pem ec2-user@<public-ip-of-instance>` (The IP is on the instance page)