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
curl --location --request POST "https://${WORKGRID_COMPANY_CODE}.workgrid.com/graphql" \
--header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
--header 'Content-Type: application/json' \
--data-raw \
  '{"query":"query notifications($spaceId: ID!, $input: NotificationsInput!) { me { space(spaceId: $spaceId) { notifications(first: 5, input: $input) { edges { node { id, view, location, expiresOn } },pageInfo { hasNextPage, endCursor } } } } }","variables":{"spaceId":"'"${WORKGRID_SPACE_ID}"'","input":{"location":"TODO","filter":{"orderBy":"DATE"}}}}'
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
                "id": "369fcdec-bd53-46f8-8fcd-a3911a4344a1",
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
                                  "text": "{{DATE(2023-03-20T10:56:11Z, SHORT)}}",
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
                  "actions": [
                    {
                      "title": "Approve",
                      "data": {
                        "data": {
                          "workgridActionableDataId": "db886683-736c-41c9-86e8-85955d65f966"
                        }
                      },
                      "style": "positive",
                      "associatedInputs": "Auto",
                      "type": "Action.Execute",
                      "verb": "submit"
                    },
                    {
                      "title": "Reject",
                      "data": {
                        "data": {
                          "workgridActionableDataId": "0007c283-df3d-429f-9e82-b3bf083453fb"
                        }
                      },
                      "style": "default",
                      "associatedInputs": "Auto",
                      "type": "Action.Execute",
                      "verb": "submit"
                    },
                    {
                      "type": "Action.ShowCard",
                      "id": "detailShowCardAction",
                      "title": "Detail",
                      "card": {
                        "type": "AdaptiveCard",
                        "version": "1.3",
                        "body": [],
                        "actions": [
                          {
                            "title": "Approve",
                            "data": {
                              "data": {
                                "workgridActionableDataId": "db886683-736c-41c9-86e8-85955d65f966"
                              }
                            },
                            "style": "positive",
                            "associatedInputs": "Auto",
                            "type": "Action.Execute",
                            "verb": "submit"
                          },
                          {
                            "title": "Reject",
                            "data": {
                              "data": {
                                "workgridActionableDataId": "0007c283-df3d-429f-9e82-b3bf083453fb"
                              }
                            },
                            "style": "default",
                            "associatedInputs": "Auto",
                            "type": "Action.Execute",
                            "verb": "submit"
                          }
                        ]
                      }
                    }
                  ]
                },
                "location": "TODO",
                "expiresOn": "2023-06-18T10:56:11Z"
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

If the response contains the following then you will be required to fetch a new user client token. See [WORKGRID_USER_CLIENT_ACCESS_TOKEN](Quick-Start-Sending-and-Retrieving-Smart-Notifications#sending-a-workgrid-smart-notification)

```json
{ "message": "Unauthorized" }
```

Now we can action on the Smart Notification that we created earlier in the tutorial by executing the `curl` command below. Note the `node.id` and `Action.data` returned above should form part of the Input params.

```shell
curl --location --request POST "https://${WORKGRID_COMPANY_CODE}.workgrid.com/graphql" \
--header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
--header 'Content-Type: application/json' \
--data-raw \
  '{"operationName":"actionNotification","variables":{"input":{"spaceId":"'"${WORKGRID_SPACE_ID}"'","notificationId":"369fcdec-bd53-46f8-8fcd-a3911a4344a1","data":{"data":{"workgridActionableDataId":"db886683-736c-41c9-86e8-85955d65f966"}}}},"query":"mutation actionNotification($input: ActionNotificationInput!) {\n actionNotification(input: $input)\n}"}'
```

You should get a response like the following:

```json
{
  "data": {
    "actionNotification": "369fcdec-bd53-46f8-8fcd-a3911a4344a1"
  }
}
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

Please visit our next tutorial [Quick Start: Rendering Smart Notifications](Quick-Start-Rendering-Smart-Notifications-surfaced-via-Unified-Experience-API) to learn how to render Smart Notifications for users to interact with.
