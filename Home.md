# Voice controlled drone

This instruction explains how to control a drone with your voice. 

_Note: This work is based on Chris Synan's previous work, with few things modified. You can see his work [here](https://www.hackster.io/veggiebenz/voice-controlled-drone-with-amazon-echo-and-3dr-iris-c9fd2a)._

## What you need
* Amazon Echo
* 3DR Solo
* A laptop (or a Raspberry Pi)

## Amazon IoT setting

1. Go to https://console.aws.amazon.com/iot/
2. Click 'Create a Resource' and click 'Create a thing'. Enter your thing's name and click 'Create'.
3. Click 'Create a certificate'. Check 'Activate' checkbox, and click '1-Click certificate create'. Download the public key, private key, and certificate.
4. Click the certificate that you just created, and click 'Actions' dropdown menu and click 'Attach a thing'.
5. Enter your thing's name and click 'Attach'.
6. Click 'Create a Resource' and click 'Create a policy'. Enter your policy name. Fill it up like below and click 'Add statement', and click 'Create'.
![](https://github.com/ypkoo/voice-controlled-drone/blob/master/wiki/images/create_policy.png)

## Lambda function setting

1. Go to https://console.aws.amazon.com/lambda/
2. Click 'Create a Lambda function', and click 'Next'.
3. Select 'AWS IoT' as your trigger. Check 'Enable trigger' checkbox and click 'Next'.

![](https://github.com/ypkoo/voice-controlled-drone/blob/master/wiki/images/configure_triggers.png)

4. Enter your lambda function name. Choose Python 2.7 as your runtime.
5. Set your role as below and click 'Next'. Click 'Create function'.
![](https://github.com/ypkoo/voice-controlled-drone/blob/master/wiki/images/lambda_setting.png)


## Alexa skills kit setting

1. Go to https://developer.amazon.com/
2. Click 'Alexa' menu, and click 'Create an Alexa skill now' at right sidebar. Click 'Add a new skill'.
3. 
