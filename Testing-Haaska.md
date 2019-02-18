After setting up haaska, you may find it useful to test the installation to make sure everything is working.

***

**Using the Lambda console**

Use the Lambda interface to test that haaska can reach your service.
1. Log in to the [Lambda console](https://console.aws.amazon.com/lambda/home).
2. Click on your "haaska" function.
3. Click on the "Test" button at the top right of the page.
4. Give the test a custom name in the "Event name" field. Copy the following JSON in to the test console:

```json
{
  "directive": {
    "header": {
      "namespace": "Alexa.Discovery",
      "name": "Discover",
      "payloadVersion": "3",
      "messageId": "1bd5d003-31b9-476f-ad03-71d471922820"
    },
    "payload": {
      "scope": {
        "type": "BearerToken",
        "token": "access-token-from-skill"
      }
    }
  }
}
```

5. Click "Create", and your test should now be listed in the drop-down box beside the "Test" button.
6. Click the "Test" button, and if the test succeeds, a green checkmark will appear. Congratulations! Your haaska function can communicate with your Home Assistant install.

If there is a problem, and the test fails, please expand the "Details" section. Copy the contents of the result text box, and see our "[Need help?](https://github.com/mike-grant/haaska/wiki#need-help)" section.

***


**Using make on your system** _(advanced)_

If you have the [AWS CLI](https://aws.amazon.com/cli/) and [`jq`](https://stedolan.github.io/jq/) installed, you can run a test by using [`make discover`](https://github.com/mike-grant/haaska/blob/9e8608cbc85a761281da8ce37833eb8680d0dcd8/Makefile#L52). This will communicate to your Lambda function, and run the same payload request as above.

This should return a JSON listing the devices exposed through the HomeAssistant API.
