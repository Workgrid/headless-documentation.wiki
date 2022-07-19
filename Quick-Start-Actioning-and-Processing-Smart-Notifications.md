# Quick Start

Welcome to our quick start guide on actioning and processing Workgrid Smart Notifications. This page will give you an introduction to our primary APIs for actioning and processing Smart Notifications in Workgrid.

# You will learn

- How to action a Workgrid Smart Notification
- How to mark a Workgrid Event as processed

# Prerequisites

- You have completed [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications)

# Actioning on a Workgrid Smart Notification

Now we will work through the process of actioning on a Smart Notification in Workgrid. Actions provide the mechanism to interact with your app. Actions are buttons that may appear in the summary section or the detail section of a Smart Notification.

# Environment Setup

Now open a terminal on your device. Before we can proceed we need to make sure you still have your environment variables configured that were used in the prerequisite tutorial:

```shell
$ env | grep WORKGRID_
WORKGRID_APP_CLIENT_ID=<OMITTED>
WORKGRID_APP_CLIENT_SECRET=<OMITTED>
WORKGRID_USERNAME=<OMITTED>
WORKGRID_COMPANY_CODE=<OMITTED>
WORKGRID_APP_CLIENT_ACCESS_TOKEN=<OMITTED>
WORKGRID_SPACE_ID=<OMITTED>
WORKGRID_USER_CLIENT_ID=<OMITTED>
WORKGRID_USER_CLIENT_SECRET=<OMITTED>
```

If these variables are not set please revisit our [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications) to set them up.

# Sending a Workgrid Smart Notification with Actions

Now let's send a notification with actions to your Workgrid user by executing the `curl` command below:

```shell
curl --request POST \
     --url https://${WORKGRID_COMPANY_CODE}.workgrid.com/v2/jobs \
     --header 'Content-Type: application/json' \
     --header "Authorization: Bearer ${WORKGRID_APP_CLIENT_ACCESS_TOKEN}" \
     --data "[
      {
        \"type\": \"notification.create\",
        \"data\": {
          \"location\": \"todo\",
          \"audience\": [
            {
              \"type\": \"email\",
              \"value\": \"${WORKGRID_USERNAME}\"
            }
          ],
          \"version\":\"3.0\",
          \"localizations\":
            {
                \"en-US\":
                  {
                    \"category\":\"Test\",
                    \"from\":
                    {
                        \"name\":\"Testing\",
                        \"iconUrl\":\"https://via.placeholder.com/64x64.png\"
                    },
                    \"summary\":
                      {
                        \"title\":\"Hello\",
                        \"body\":\"World\"
                      },
                      \"actions\":
                        [
                            {
                                \"type\":\"Action.Submit\",
                                \"displayInSummary\":true,
                                \"data\":
                                  {
                                    \"approve\":true
                                  },
                                \"actionType\":\"primary\",
                                \"title\":\"Approve\"
                            },
                            {
                                \"type\":\"Action.Submit\",
                                \"displayInSummary\":true,
                                \"data\":
                                  {
                                    \"approve\":false
                                  },
                                \"actionType\":\"destructive\",
                                \"title\":\"Reject\"
                            }
                        ]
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
    "jobId": "bf692e05-e0ad-4fab-b5fa-7a43fccb903f",
    "jobType": "notification.create",
    "jobStatus": "processing",
    "correlationId": "7c79c844-b25e-4cd5-b295-2159a0f75cc6"
  }
]
```

If the response contains the following then you will be required to fetch a new app client token. See [WORKGRID_APP_CLIENT_ACCESS_TOKEN](Quick-Start-Sending-and-Retrieving-Smart-Notifications#sending-a-workgrid-smart-notification)

```json
{ "message": "Unauthorized" }
```

Now we can fetch the Smart Notification that we sent earlier in the tutorial by executing the following `curl` command:

```shell
curl --request GET \
     --url "https://${WORKGRID_COMPANY_CODE}.workgrid.com/v1/todo?orderBy=date" \
     --header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
     --header 'Accept: application/vnd.com.workgrid.ast+json;version=1' \
     --header "x-workgrid-space: ${WORKGRID_SPACE_ID}"
```

The response will look something like this:

```json
{
  "notifications": [
    {
      "id": "c6cf65ef-bb01-442d-b449-9b2943ab2d03",
      "correlationId": "4c930f6a-c6ab-45eb-9f15-309926d0f72a",
      "priority": "informational",
      "category": "Test",
      "hiddenBefore": "2022-07-12T13:27:45.876Z",
      "hiddenAfter": "2022-10-10T13:27:45.876Z",
      "actionStatus": "none_taken",
      "displayLifecycle": "simple",
      "sortValue": "00009000300000000000000000001657632467",
      "section": "todo",
      "isVisible": true,
      "version": 3,
      "actions": [
        {
          "type": "Action.Submit",
          "data": {
            "workgridActionableDataId": "02e32eb8-6547-4a25-8356-9cd62b762fec"
          },
          "actionType": "primary",
          "title": "Approve",
          "displayInSummary": true,
          "causesValidation": true,
          "id": "Approve"
        },
        {
          "type": "Action.Submit",
          "data": {
            "workgridActionableDataId": "45b2fca1-1e8e-47fc-93f1-3b53373308c3"
          },
          "actionType": "destructive",
          "title": "Reject",
          "displayInSummary": true,
          "causesValidation": true,
          "id": "Reject"
        }
      ],
      "from": {
        "name": "Testing",
        "iconUrl": "https://via.placeholder.com/64x64.png"
      },
      "isDeletable": true,
      "title": {
        "type": "Title",
        "children": [
          {
            "type": "paragraph",
            "children": [
              {
                "type": "text",
                "value": "Hello"
              }
            ]
          }
        ]
      },
      "body": {
        "type": "Body",
        "children": [
          {
            "type": "paragraph",
            "children": [
              {
                "type": "text",
                "value": "World"
              }
            ]
          }
        ]
      }
    }
  ]
}
```

If the response contains the following then you will be required to fetch a new user client token. See [WORKGRID_USER_CLIENT_ACCESS_TOKEN](Quick-Start-Sending-and-Retrieving-Smart-Notifications#sending-a-workgrid-smart-notification)

```json
{ "message": "Unauthorized" }
```

Now we can action on the Smart Notification that we created earlier in the tutorial by executing the `curl` command below. Note the `notification.id` returned above should form part of the URL.

```shell
curl --request POST \
     --url "https://${WORKGRID_COMPANY_CODE}.workgrid.com/v1/usernotifications/c6cf65ef-bb01-442d-b449-9b2943ab2d03/action" \
     --header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
     --header 'Content-Type: application/json' \
     --header "x-workgrid-space: ${WORKGRID_SPACE_ID}" \
     --data "
        {
          \"type\": \"Action.Submit\",
          \"data\":
            {
              \"workgridActionableDataId\": \"02e32eb8-6547-4a25-8356-9cd62b762fec\"
            }
        }
      "
```

You should get a response like the following:

```json
{ "status": "success", "data": null }
```

Congratulations! You have delivered, retrieved and actioned a Smart Notification in Workgrid. Next step is to update the event as processed.

# Marking the Event as Processed

Workgrid events provide apps the ability to determine what action a user undertook when actioning on a Smart Notification. This ensures that app developers can complete applicable business logic based on the event content. Workgrid provides the ability to receive events via webhook or polling. This tutorial focuses on receiving events via polling.

Now let's get the unprocessed events by executing the `curl` command below:

```shell
curl --request GET \
     --url https://${WORKGRID_COMPANY_CODE}.workgrid.com/v2/events \
     --header 'Content-Type: application/json' \
     --header "Authorization: Bearer ${WORKGRID_APP_CLIENT_ACCESS_TOKEN}"
```

You should get a response like the following:

```json
{
  "items": [
    {
      "eventId": "31948b35-c594-43be-b1e4-07aef453e1a1",
      "eventType": "Notification.Action",
      "eventStatus": "unprocessed",
      "eventData": {
        "approve": true
      },
      "userName": "<OMITTED>",
      "userId": "<OMITTED>",
      "notificationId": "c6cf65ef-bb01-442d-b449-9b2943ab2d03",
      "correlationId": "aeb604f3-bdc4-4d39-aeb0-2838e741263f"
    }
  ]
}
```

Now let's update the event status to `processed` by executing the `curl` command below. Note the `eventId` returned above should form part of the URL.

```shell
curl --request PUT \
     --url https://${WORKGRID_COMPANY_CODE}.workgrid.com/v2/events/31948b35-c594-43be-b1e4-07aef453e1a1/status \
     --header 'Content-Type: application/json' \
     --header "Authorization: Bearer ${WORKGRID_APP_CLIENT_ACCESS_TOKEN}" \
     --data "
        {
          \"status\": \"processed\"
        }
      "
```

You should get a response like the following:

```json
{
  "eventId": "31948b35-c594-43be-b1e4-07aef453e1a1",
  "eventStatus": "processed"
}
```

Congratulations! You have obtained and updated the status on an unprocessed event.

Please visit our next tutorial [Quick Start: Rendering Smart Notifications](Quick-Start-Rendering-Smart-Notifications) to learn how to render Smart Notifications for users to interact with.
