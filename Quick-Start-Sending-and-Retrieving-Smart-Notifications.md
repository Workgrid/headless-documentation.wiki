# Quick Start

Welcome to our quick start guide on sending and retrieving Workgrid Smart Notifications. This page will give you an introduction to two of our primary APIs to send and retrieve Smart Notifications in Workgrid.

# You will learn

- How to provision Workgrid app credentials
- How to send a Workgrid Smart Notification
- How to provision credentials for our client APIs
- How to retrieve a Workgrid Smart Notification

# Prerequisites

- You have access to a Workgrid tenant
- You are an _Organization Admin_ in your Workgrid tenant
- Have access to a terminal with `curl` available. Please note that the examples shown below use the Terminal app on MacOS.

# Provisioning App Credentials

The first step is to open your web browser and navigate to `https://${companyCode}.workgrid.com/console` and sign in. After signing in to the Workgrid Console navigate to the "Apps" section by clicking on the item below:

[[assets/apps-navigation.png|alt=Apps navigation]]

Click "Install App" and then "Create Custom"

[[assets/create-custom-app.png|alt=Create custom app]]

Enter an "App Name", choose an image, and click the "Smart Notifications" toggle. Once done click "Install".

[[assets/creating-custom-app-install.gif|alt=Creating custom app]]

Be sure to save the `clientId` and `clientSecret`. You will not be able to retrieve the password again. Keep your browser open as it will be used later in this tutorial.

# Sending a Workgrid Smart Notification

Now we will work through the process of sending a Smart Notification to yourself in Workgrid. Smart Notifications are a flexible framework to deliver content to Workgrid users. In this tutorial we will be sending a Smart Notification that only contains the minimal amount of content. You can find more information about Smart Notifications and their capabilities [here](Reference-Smart-Notifications).

Now open a terminal on your device. We will be setting some environment variables so the commands below may need to be tailored to your platform if your shell isn't compatible with bash or zsh. To start we'll set environment variables for the app credentials, company code, and the user we want to send the notification to which is most likely yourself.

```shell
export WORKGRID_APP_CLIENT_ID=<REPLACE-WITH-CLIENT-ID>
export WORKGRID_APP_CLIENT_SECRET=<REPLACE-WITH-CLIENT-SECRET>
export WORKGRID_USERNAME=<REPLACE-WITH-YOUR-EMAIL-ADDRESS-FROM-YOUR-WORKGRID-PROFILE>
export WORKGRID_COMPANY_CODE=<REPLACE-WITH-YOUR-COMPANY-CODE>
```

Let's confirm they are set on your environment. On a \*nix we can do that by running the command below:

```shell
$ env | grep WORKGRID_
WORKGRID_APP_CLIENT_ID=<OMITTED>
WORKGRID_APP_CLIENT_SECRET=<OMITTED>
WORKGRID_USERNAME=<OMITTED>
WORKGRID_COMPANY_CODE=<OMITTED>
```

Before we can send a smart notification we need to get an authentication token using an OAuth 2 client credentials grant. Run the command below to retrieve the token.

```shell
curl --request POST \
     -u $WORKGRID_APP_CLIENT_ID:$WORKGRID_APP_CLIENT_SECRET \
     --url https://auth.${WORKGRID_COMPANY_CODE}.workgrid.com/oauth2/token \
     --header 'Content-Type: application/x-www-form-urlencoded' \
     --data "client_id=${WORKGRID_APP_CLIENT_ID}" \
     --data "grant_type=client_credentials"
```

The response will look something like this:

```json
{
  "access_token": "<OMITTED>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

Take the value of the `access_token` and store it in an environment variable named `WORKGRID_APP_CLIENT_ACCESS_TOKEN` by running a command like the following:

```shell
export WORKGRID_APP_CLIENT_ACCESS_TOKEN="<REPLACE-WITH-ACCESS-TOKEN>"
```

Now let's send a notification to your Workgrid user by executing the `curl` command below:

```shell
curl --request POST \
     --url https://${WORKGRID_COMPANY_CODE}.workgrid.com/v2/jobs \
     --header 'Content-Type: application/json' \
     --header "Authorization: Bearer ${WORKGRID_APP_CLIENT_ACCESS_TOKEN}" \
     --data "[
      {
        \"type\": \"notification.create\",
        \"data\": {
          \"location\": \"toknow\",
            \"audience\": [
                {
                    \"type\": \"email\",
                    \"value\": \"${WORKGRID_USERNAME}\"
                }
            ],
            \"version\": \"3.0\",
            \"localizations\": {
                \"en-US\": {
                    \"category\": \"Test\",
                    \"from\": {
                        \"name\": \"Quick Start App\",
                        \"iconUrl\": \"https://via.placeholder.com/64x64.png\"
                    },
                    \"summary\": {
                         \"title\": \"Hello\",
                          \"body\": \"World\"
                    }
                }
            }
        }
      }
    ]"
```

You should get a response like the following:

```json
[
  {
    "jobId": "8aca3d2d-589f-4711-9bb5-ceb15d2a3abc",
    "jobType": "notification.create",
    "jobStatus": "processing",
    "correlationId": "2ab3e645-cc24-434f-99a7-2016110625f4"
  }
]
```

The `jobStatus` of `processing` means Workgrid is now processing your request to send a Smart Notification. If you would like to see the status of this job and confirm it has been completed run the following command in your terminal by adding the `jobId` after the `/v2/jobs` in the URL.

```shell
curl --request GET \
     --url https://${WORKGRID_COMPANY_CODE}.workgrid.com/v2/jobs/8aca3d2d-589f-4711-9bb5-ceb15d2a3abc \
     --header 'Content-Type: application/json' \
     --header "Authorization: Bearer ${WORKGRID_APP_CLIENT_ACCESS_TOKEN}"
```

If the job has completed successfully `jobStatus` will have a value of `completed`.

```json
{
  "jobId": "8aca3d2d-589f-4711-9bb5-ceb15d2a3abc",
  "jobType": "notification.create",
  "jobStatus": "completed",
  "correlationId": "2ab3e645-cc24-434f-99a7-2016110625f4"
}
```

Before continuing, confirm that the `jobStatus` is `completed`. Keep your terminal open as we'll use it later in this tutorial.

# Provisioning Client Credentials

Go back to the browser tab from when you provisioned App credentials earlier and click on the "Toolbars" navigation item as shown below:

[[assets/toolbar-navigation-item.png|alt=Toolbar navigation item]]

Once in the Toolbar section click "Add Toolbar":

[[assets/add-toolbar.png|alt=Add Toolbar]]

Then fill in the "Name", "Description" and click "Generate Credentials":

[[assets/adding-a-toolbar.gif|alt=Adding a Toolbar]]

Be sure to save the `clientId` and `clientSecret`. You will not be able to retrieve the password again. You can now close your browser window.

# Retrieving a Workgrid Smart Notification

Now we'll work through the process of retrieving the notification that you sent to yourself earlier in the tutorial. Before we can retrieve a Smart Notification we need to grab the id of the Space that you'll be using for this tutorial. In your browser navigate to the Spaces section by clicking on the "Spaces" navigation item.

<img width="578" alt="spaces navigation item" src="https://user-images.githubusercontent.com/30676203/226614344-80981c5d-69b5-4272-ab7e-84cdb0bead35.png">


Find the space you'd like to use in the list and click the "pencil icon" to the right of the space name. Once on the edit screen for the space you can find the space id as shown below:

[[assets/space-id.png|alt=Space edit screen]]

Now go back to your terminal from the previous part of this tutorial. We need to add another environment variable to represent the space id as well as the client credentials we provisioned in the previous section.

```shell
export WORKGRID_SPACE_ID=<REPLACE-WITH-SPACE-ID>
export WORKGRID_USER_CLIENT_ID=<REPLACE-WITH-USER-CLIENT-ID>
export WORKGRID_USER_CLIENT_SECRET=<REPLACE-WITH-USER-CLIENT-SECRET>
```

Let's confirm we have set it by running the command below and ensuring that the variable we set is populated with the correct value.

```shell
$ env | grep WORKGRID_
WORKGRID_SPACE_ID=<OMITTED>
WORKGRID_USER_CLIENT_ID=<OMITTED>
WORKGRID_USER_CLIENT_SECRET=<OMITTED>
```

Similar to before when getting the token for the application, we will rerun the OAuth 2 token request with our new user client id and secret. This is necessary before we can retrieve a Smart Notification. Run the command below to retrieve the token.

```shell
curl --request POST \
     -u $WORKGRID_USER_CLIENT_ID:$WORKGRID_USER_CLIENT_SECRET \
     --url https://auth.${WORKGRID_COMPANY_CODE}.workgrid.com/oauth2/token \
     --header 'Content-Type: application/x-www-form-urlencoded' \
     --data "client_id=${WORKGRID_USER_CLIENT_ID}" \
     --data "grant_type=client_credentials"
```

The response will look something like this:

```json
{
  "access_token": "<OMITTED>",
  "expires_in": 3600,
  "token_type": "Bearer"
}
```

Take the value of the `access_token` and store it in an environment variable named `WORKGRID_USER_CLIENT_ACCESS_TOKEN` by running a command like the following:

```shell
export WORKGRID_USER_CLIENT_ACCESS_TOKEN="<REPLACE-WITH-ACCESS-TOKEN>"
```

Once we have this token we can now use it to generate a token that will allow us to impersonate a user in Workgrid so we can interact with the Workgrid APIs on their behalf. To do that execute the following request:

```shell
curl --request POST \
     --url https://${WORKGRID_COMPANY_CODE}.workgrid.com/v2/tokens \
     --header 'Content-Type: application/json' \
     --header "Authorization: Bearer ${WORKGRID_USER_CLIENT_ACCESS_TOKEN}" \
     --data "
      {
        \"username\": \"${WORKGRID_USERNAME}\",
        \"expiresIn\": 3600
      }"
```

The response will look something like this:

```json
{
  "token": "<OMITTED>",
  "apiHost": "${WORKGRID_COMPANY_CODE}.workgrid.com"
}
```

Take the value of the `token` and store it in an environment variable named `WORKGRID_USER_TOKEN` by running a command like the following:

```shell
export WORKGRID_USER_TOKEN="<REPLACE-WITH-TOKEN>"
```

Now we can fetch the Smart Notification that we sent earlier in the tutorial. Execute the following command:

```shell
curl --location --request POST "https://${WORKGRID_COMPANY_CODE}.workgrid.com/graphql" \
--header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
--header 'Content-Type: application/json' \
--data-raw \
  '{"query":"query notifications($spaceId: ID!, $input: NotificationsInput!) { me { space(spaceId: $spaceId) { notifications(first: 5, input: $input) { edges { node { id, view, location, expiresOn } },pageInfo { hasNextPage, endCursor } } } } }","variables":{"spaceId":"'"${WORKGRID_SPACE_ID}"'","input":{"location":"TOKNOW","filter":{"orderBy":"DATE"}}}}'
```

The response will look something like this:

```json
{
  "data": {
    "me": {
      "id": "84492f1d-a5b0-4ea6-8ac8-3eb7e5163d5b",
      "space": {
        "notifications": {
          "edges": [
            {
              "node": {
                "id": "d1eb0a89-d47d-42cf-8707-840ba34280c6",
                "view": {
                  "type": "AdaptiveCard",
                  "version": "1.3",
                  "body": [
                    {
                      "type": "Container",
                      "id": "summaryHeading",
                      "items": [
                        {
                          "type": "ColumnSet",
                          "separator": true,
                          "columns": [
                            {
                              "type": "Column",
                              "width": "auto",
                              "items": [
                                {
                                  "type": "Image",
                                  "size": "small",
                                  "altText": "Quick Start App",
                                  "url": "https://via.placeholder.com/64x64.png"
                                }
                              ]
                            },
                            {
                              "type": "Column",
                              "width": "stretch",
                              "items": [
                                {
                                  "type": "ColumnSet",
                                  "columns": [
                                    {
                                      "type": "Column",
                                      "items": [
                                        {
                                          "type": "TextBlock",
                                          "text": "Quick Start App"
                                        },
                                        {
                                          "type": "TextBlock",
                                          "text": "Test",
                                          "spacing": "None",
                                          "size": "Small",
                                          "weight": "Lighter",
                                          "color": "default"
                                        }
                                      ]
                                    }
                                  ]
                                }
                              ]
                            },
                            {
                              "type": "Column",
                              "width": "auto",
                              "items": [
                                {
                                  "type": "TextBlock",
                                  "text": "{{DATE(2023-03-20T10:49:13Z, SHORT)}}",
                                  "horizontalAlignment": "Right",
                                  "size": "Small",
                                  "weight": "Lighter",
                                  "color": "default"
                                }
                              ]
                            }
                          ]
                        }
                      ]
                    },
                    {
                      "type": "Container",
                      "id": "summaryBody",
                      "items": [
                        {
                          "type": "TextBlock",
                          "wrap": true,
                          "weight": "bolder",
                          "size": "medium",
                          "spacing": "default",
                          "separator": false,
                          "text": "Hello"
                        },
                        {
                          "wrap": true,
                          "separator": false,
                          "spacing": "default",
                          "size": "medium",
                          "weight": "default",
                          "color": "default",
                          "type": "TextBlock",
                          "text": "World!\n"
                        }
                      ]
                    }
                  ],
                  "actions": []
                },
                "location": "TOKNOW",
                "expiresOn": "2023-06-18T10:49:13Z"
              }
            }
          ],
          "pageInfo": {
            "hasNextPage": false,
            "endCursor": null
          }
        }
      }
    }
  }
}
```

Congratulations! You have delivered and retrieved your first Smart Notification in Workgrid. Please visit our next tutorial [Quick Start: Actioning and Processing Smart Notifications](Quick-Start-Actioning-and-Processing-Smart-Notifications) to learn how to create Smart Notifications that capture an action from a user.
