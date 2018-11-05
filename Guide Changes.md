# Guide Changes

Note: Should have a "how to update haaska" page.

**Step 1**
- Update version of Home Assistant mentioned
- Include pre-requisite to generate a long lived token

**Step 3**
- Be more explicit about how Alexa must be added to the configuration.yaml file

**Step 4**
- Update the parameter list for config.json, make it its own page?

**Step 5**
- Break out Docker mention to separate line

**Step 6**
- In pre-requisite page, list having a developer account with Amazon, and an AWS account
- Change link to Developer Console to be "https://developer.amazon.com/home.html"
- Break out other steps, and Login With Amazon is no longer under the Apps section
- When creating a new security profile, you must add a description. This is essential, or else you won't be "approved", and you won't be able to Enable/Account Link when trying to use the skill
- Go to "Web Settings" tab, and make note of client id and secret there


An Example Client ID
`amzn1.application-oa2-client.g5YGP01PVFQhxNRl0y8fIzutp8G8qpUr`

An Example Client Secret
`bmy7z3kajWZScslWRcDhjq1pN3zs57CzOkuI4ExKtQzuDqU3WEOmucMgSZm2FxpB`


**Step 7**
- Instead of providing article link, mention that we will list all steps that were accurate as of writing, and to refer to article if anything is different
- Link directly to Alexa Skills Kit at this point  https://developer.amazon.com/alexa/console/ask
- Include amazon steps:

---

1. Open the Amazon Developer Console in a browser.
2. Click the Create Skill button.
3. Enter the Skill name. Note that your skill's name must not indicate that it's functionality is limited. For example, you should not use "basic", "reduced" or "simple" in the title of your skill. The skill will default to English (US). Change the Default language using the drop-down, if you are targeting a different region/language. See Build Smart Home Skills in Multiple Languages to see the device categories that are supported for each language.
4. Under Choose a model to add to your skill page, select Smart Home, which is a pre-built model, and click Create skill.
5. Under Payload Version, select v3.
6. Click Save and copy Your Skill ID to the clipboard. The ID will be in a format similar to the following: amzn1.ask.skill.1a2b55555-c325-1234-d56e-1f234d5e6a78

For more information on how to use the developer console, see Manage Skills in the Developer Console.

Next, you will create a Lambda function so that you can configure the Smart Home service endpoint.

---

An example Skill ID `amzn1.ask.skill.ed66dfa4-1185-492e-bf6e-1f70e90fb018`

---

**Step 6, continued**
- More Amazon instructions, modified:

---

 _Create an IAM Role for Lambda_
1. If you haven't worked with Lambda before, you will need to create an Identity and Access Management (IAM) role that enables basic execution. To create an IAM role. Navigate to the IAM console. If you already have a role that enables Lambda basic execution, skip to the next section.

2. Choose Roles and click Create Role.
3. Select Lambda under AWS Service Role, and click Next.
4. Type "basic" in the filter box and choose the AWSLambdaBasicExecutionRole, and click Next.
5. Enter a name that identifies this role, such as "LambdaBasic" and click Create role.

---

_Create a Lambda function and add code_

1. On the AWS page, go to "Services" in the top bar. Under the Compute section, click on Lambda.

2. The region is displayed in the upper right corner. Providing your Lambda function in the correct region prevents latency issues.

    Make sure you’ve selected:
    - N.Virginia for English (US) or English (CA) skills
    - EU (Ireland) region for English (UK), English (IN), German or French (FR) skills
    - US West (Oregon) for Japanese and English (AU) skills.


3. Click "Create Function".
4. Select "Author from scratch", and enter the following information:

Field         | Setting
--------------|------------------------
Name          | Haaska
Runtime       | Python 3.6
Role          | Choose an existing role
Existing Role | "LambdaBasic"



5. Click Create Function. Your function should be created and you will move to Configuration.


6. In the Configuration designer, under Add triggers select the Alexa Smart Home trigger.

7. In the Configure triggers section, add the Skill ID from the developer console in the Application ID box.

8. Leave Enable trigger checked. This enables the Amazon Alexa service to call your Lambda function. If you don't enable it when you create, you will not be able to enable it in the console later.

9. Click Add and then click Save (at the top right).

10. At the top of the page, select the Lambda function to display the function code. The following is an example of the Lambda function:

11. In the Function code section, change "Code entry type" to "Upload a .zip file".
12. Click Upload, and select the `haaska.zip` file you made earlier.
13. Change the handler to `haaska.event_handler`. Click Save at the top right.

---

**Step 6, again**
- Add explicit link to test page, and make sure test is accurate

- Add mention to make note of ARN field at top right. It may look like:
`arn:aws:lambda:us-east-1:111234567890:function:Haaska`

- Go back to Alexa Console: https://developer.amazon.com/alexa/console/ask
- Locate your skill, and click Edit.
- Under `2. Smart Home service endpoint`, in the Default endpoint box, provide the ARN number from the Lambda function and click Save.


In the `Section 3. Account Linking`, click Setup Account Linking.


Field                                | Setting
-------------------------------------|--------------------------------------------
Authorization URI                    | `https://www.amazon.com/ap/oa`
Access Token URI                     | `https://api.amazon.com/auth/o2/token`
Client ID                            | _The Client ID you copied from earlier_
Client Secret                        | _The Client Secret you copied from earlier_
Client Authentication Scheme         | HTTP Basic (Recommended)
Scope                                | _Click `+ Add Scope` and enter:_ `profile`
Domain List                          | _Not used_
Default Access Token Expiration Time | _Not used_

- You will see a list of Redirect URIs. Please copy these down.
- Click Save at the top right.

- Go back to the Developer Console, and choose "Login With Amazon".
- Click on Security Profiles, and click on the one you created earlier.
- Go to the Web Settings tab, and click Edit at the bottom right.
- In "Allowed Return URLs", add each one, and click Save.

#### MORE GUIDE CHANGES

**Step 9**
- Instead of having test instructions here (they're used much earlier), go to a final setup page
- Revise the usage page to better reflect current controls
