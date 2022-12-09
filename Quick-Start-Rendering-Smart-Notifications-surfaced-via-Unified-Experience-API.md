# Quick Start

Welcome to our quick start guide on Rendering Smart Notifications surfaced via our Unified Experience API. This page will give you an introduction to how you can begin to render Smart Notifications in your client.

# You will learn

- About the major structural components of a Smart Notification surfaced via our Unified Experience API
- How to render a Smart Notifications

# Prerequisites

- You have completed [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications)
- You have a modern browser such as Chrome or Firefox available on your device
- You have familiarity with JavaScript and the HTML Document Object Model (DOM)
- You have access to a `git` client in which to clone a repository to your local device
- You have access to a text editor to edit HTML and JavaScript

# Before We Start

In writing this quick start tutorial our goal is to focus on the Smart Notification concepts that are important to learn and not get bogged down on how we explicitly render the components. For this reason we're avoiding popular UI libraries and frameworks like Angular and React. Similarly, we're also avoiding using low-level JavaScript APIs (e.g. [createElement](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement) and [createTextNode](https://developer.mozilla.org/en-US/docs/Web/API/Document/createTextNode)) to facilitate element creation as that'll distract from the learning objective.

In this tutorial we'll be using a library called [hyperscript](https://github.com/hyperhype/hyperscript) to facilitate the creation of HTML DOM elements. It provides just enough abstraction to not create a distraction and keep our focus on learning Smart Notification concepts.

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

# Structural Components of a Smart Notification

The best way to understand the structural components of a Smart Notification is to send yourself a Smart Notification and retrieve it. We will then review the response we got back from our API.

Run the following `curl` command in your terminal to send your Smart Notification. Remember you may need to refresh your OAuth 2 token if your credentials have expired.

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
            \"title\": \"Rendering Hello World\",
            \"body\": \"Sample body text with text that can be **bold**, _italicized_, [hyperlinked](https://www.workgrid.com). Data can also be displayed \n1. In \n2. A \n3. list\",
            \"image\": {
              \"url\": \"https://via.placeholder.com/64x64.png?text=Summary%20Image\",
              \"altText\": \"Summary Image\"
            }
          },
          \"actions\": [
            {
              \"type\": \"Action.Submit\",
              \"actionType\": \"primary\",
              \"title\": \"Primary Submit Action\",
              \"data\": {
                \"user-action\": \"primary-action\"
              },
              \"displayInSummary\": false
            },
            {
              \"type\": \"Action.OpenUrl\",
              \"actionType\": \"transparent\",
              \"title\": \"Go to Workgrid\",
              \"url\": \"https://www.workgrid.com\",
              \"displayInSummary\": false
            }
          ],
          \"detail\": {
            \"type\": \"card\",
            \"body\": [
              {
                \"type\": \"ColumnSet\",
                \"columns\": [
                  {
                    \"type\": \"Column\",
                    \"items\": [
                      {
                        \"type\": \"TextBlock\",
                        \"text\": \"Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Nulla posuere sollicitudin aliquam ultrices sagittis orci a. Luctus accumsan tortor posuere ac ut consequat. Pellentesque eu tincidunt tortor aliquam nulla facilisi cras fermentum.\"
                      }
                    ]
                  },
                  {
                    \"type\": \"Column\",
                    \"items\": [
                      {
                        \"type\": \"TextBlock\",
                        \"text\": \"Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Lectus sit amet est placerat. Risus nullam eget felis eget nunc. Non tellus orci ac auctor augue mauris augue neque.\"
                      }
                    ]
                  },
                  {
                    \"type\": \"Column\",
                    \"items\": [
                      {
                        \"type\": \"TextBlock\",
                        \"text\": \"Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Praesent semper feugiat nibh sed pulvinar proin gravida hendrerit. Nisl nisi scelerisque eu ultrices vitae. Faucibus ornare suspendisse sed nisi lacus.\"
                      }
                    ]
                  }
                ]
              }
            ]
          }
        }
      }
    }
  }
]"
```

Now we'll retrieve this Smart Notification, via our Unified Experience API, and talk about all its major properties in turn. Run the following command to retrieve the notification:

```shell
curl --location --request POST "https://${WORKGRID_COMPANY_CODE}.workgrid.com/graphql" \
--header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
--header 'Content-Type: application/json' \
--data-raw \
  '{"query":"query notifications($spaceId: ID!, $input: NotificationsInput!) { me { space(spaceId: $spaceId) { notifications(first: 5, input: $input) { edges { node { id, view, location } },pageInfo { hasNextPage, endCursor } } } } }","variables":{"spaceId":"'"${WORKGRID_SPACE_ID}"'","input":{"location":"TOKNOW","filter":{"orderBy":"DATE"}}}}'
```

You should get a response like this:

```json
{
  "data": {
    "me": {
      "space": {
        "notifications": {
          "edges": [
            {
              "node": {
                "id": "7486e003-e1f1-47d1-b340-b3279010e98e",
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
                                  "text": "{{DATE(2022-12-09T10:41:39Z, SHORT)}}",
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
                      "type": "ColumnSet",
                      "columns": [
                        {
                          "type": "Column",
                          "width": 1,
                          "items": [
                            {
                              "type": "TextBlock",
                              "wrap": true,
                              "weight": "bolder",
                              "size": "medium",
                              "spacing": "default",
                              "separator": false,
                              "text": "Rendering Hello World"
                            },
                            {
                              "wrap": true,
                              "separator": false,
                              "spacing": "default",
                              "size": "medium",
                              "weight": "default",
                              "color": "default",
                              "type": "TextBlock",
                              "text": "Sample body text with text that can be **bold**, *italicized*, [hyperlinked](https://workgridsoftware.dev.workgrid.com/v1/tracking?urlId=d125d658-7040-4276-8bf2-48523ff8602b\\&url=aHR0cHM6Ly93d3cud29ya2dyaWQuY29t). Data can also be displayed \n\n1.  In \n2.  A \n3.  list\n"
                            }
                          ]
                        },
                        {
                          "type": "Column",
                          "spacing": "small",
                          "items": [
                            {
                              "altText": "Summary Image",
                              "style": "default",
                              "url": "https://via.placeholder.com/64x64.png?text=Summary%20Image",
                              "type": "Image"
                            }
                          ]
                        }
                      ]
                    }
                  ],
                  "actions": [
                    {
                      "type": "Action.ShowCard",
                      "title": "Detail",
                      "card": {
                        "type": "AdaptiveCard",
                        "version": "1.3",
                        "body": [
                          {
                            "separator": false,
                            "type": "ColumnSet",
                            "columns": [
                              {
                                "separator": false,
                                "type": "Column",
                                "items": [
                                  {
                                    "wrap": true,
                                    "separator": false,
                                    "color": "default",
                                    "type": "TextBlock",
                                    "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Nulla posuere sollicitudin aliquam ultrices sagittis orci a. Luctus accumsan tortor posuere ac ut consequat. Pellentesque eu tincidunt tortor aliquam nulla facilisi cras fermentum.\n"
                                  }
                                ]
                              },
                              {
                                "separator": false,
                                "type": "Column",
                                "items": [
                                  {
                                    "wrap": true,
                                    "separator": false,
                                    "color": "default",
                                    "type": "TextBlock",
                                    "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Lectus sit amet est placerat. Risus nullam eget felis eget nunc. Non tellus orci ac auctor augue mauris augue neque.\n"
                                  }
                                ]
                              },
                              {
                                "separator": false,
                                "type": "Column",
                                "items": [
                                  {
                                    "wrap": true,
                                    "separator": false,
                                    "color": "default",
                                    "type": "TextBlock",
                                    "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Praesent semper feugiat nibh sed pulvinar proin gravida hendrerit. Nisl nisi scelerisque eu ultrices vitae. Faucibus ornare suspendisse sed nisi lacus.\n"
                                  }
                                ]
                              }
                            ]
                          }
                        ],
                        "actions": [
                          {
                            "title": "Primary Submit Action",
                            "data": {
                              "data": {
                                "workgridActionableDataId": "42c58c9a-db4a-49fd-91f1-3d882235b2df"
                              }
                            },
                            "style": "positive",
                            "associatedInputs": "Auto",
                            "type": "Action.Submit"
                          },
                          {
                            "title": "Go to Workgrid",
                            "url": "https://workgridsoftware.dev.workgrid.com/v1/tracking?urlId=ded8fa5e-0fc2-4c7a-bb5e-41305b582258&url=aHR0cHM6Ly93d3cud29ya2dyaWQuY29t",
                            "type": "Action.OpenUrl"
                          }
                        ]
                      }
                    }
                  ]
                },
                "location": "TOKNOW"
              }
            }
          ],
          "pageInfo": { "hasNextPage": false, "endCursor": null }
        }
      }
    }
  }
}
```

## Notification properties

There are a number of properties at the top-level of a notification that are of particular importance when rendering a Smart Notification. Not all are discussed here, but we'll call a few out that will be part of the renderer in this tutorial. See the inline comments in the JSON sample below:

```js
{
  "data": {
    "me": {
      "space": {
        "notifications": {
          "edges": [
            {
              "node": {
                /* The id of notification. */
                "id": "75f0a67b-3c8a-4b42-80c4-d29e73b7fa29",
                "view": {
                  /* other properties omitted for brevity */

                  /* The view represents the content of the notification. */

                }
                /* The location of notification. This can be TODO or TOKNOW */
                "location": "TOKNOW"
              }
            }
          ],
          "pageInfo": {
            /* Used to indicate whether more edges exist following the set defined by the clients arguments. */
            "hasNextPage": false,
            /* The cursor corresponding to the last node in edges */
            "endCursor": null
          }
        }
      }
    }
  }
}

```

# Rendering a Smart Notification

For the remainder of this tutorial we'll be building our renderer. When we're complete with this section our renderer will produce a Smart Notification that looks like this:

[[assets/notification-summary-view.png|alt=notification]]

Using the terminal on your device `clone` the repository we'll be using for this tutorial by running the command below:

```shell
git clone https://github.com/Workgrid/headless-documentation.git
```

You should see output like this:

```shell
$ git clone https://github.com/Workgrid/headless-documentation.git
Cloning into 'headless-documentation'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), 4.44 KiB | 4.44 MiB/s, done.
```

Then change to the directory where we will be working by running the command below:

```shell
cd headless-documentation/quick-start-json-based-notification-renderer
```

There are two files in this folder: `index-start.html` and `index-complete.html`. We will be starting with `index-start.html` to build our renderer. If you have any trouble along the way refer to the `index-complete.html` file as it represents the completed tutorial. Now open the `index-start.html` file in your text editor as well as a browser.

Before we get to building our renderer we will touch on a few items in this HTML file that will help set the stage for the builder. First and foremost we have a few constants to set namely your `WORKGRID_COMPANY_CODE`, `WORKGRID_SPACE_ID`, and `WORKGRID_USER_TOKEN`. They are grouped together like this in the file:

```js
const WORKGRID_COMPANY_CODE = "<company-code>";
const WORKGRID_SPACE_ID = "<space-id>";
const WORKGRID_USER_TOKEN = "<user-token>";
```

Due to CORS ([Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)) we cannot dynamically fetch the user token so you will have to periodically resort to the `curl` commands from the [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications) tutorial to get a token and update the `WORKGRID_USER_TOKEN` constant.

Near the bottom of the file you will find a function named `retrieveNotifications`. This function will fetch the notifications you sent earlier in the tutorial. Further up in the HTML file you will find a function named `renderNotification` as shown below:

```js
async function renderNotification({ node }) {}
```

```js
async function createAdaptiveCardInstance(notificationId) {}
```

This is where most of the code will go to create our renderer.

## Notification Rendering function

The `renderNotification` is where we will accomplish three major tasks. The first will be to create a `notification` element which will be added to the DOM. The second will be to render the node view. The third and final task adds delete capabilities to the `notification` element, if applicable.

Here is the code of the `renderNotification` function to implement these two tasks:

```js
const container = h("div.notification-container", {
  id: node.id,
});

let adaptiveCard = createAdaptiveCardInstance(node.id);
adaptiveCard.parse(node.view);
// Render the card to an HTML element and append to DOM
container.append(adaptiveCard.render());

if (node.isDeletable) {
  container.append(
    h("button.btn.delete", { onclick: deleteHandler }, "Delete")
  );
}

return container;
```

Here we use the `h` function to create a `notification` DOM element. Next we render the node view and append to the `notification` DOM element using the [append](https://developer.mozilla.org/en-US/docs/Web/API/Element/append) function. Finally if the node is deletable we append delete capabilities.

Place this code inside the body of the `renderNotification` function as shown below:

```udiff
       renderNotification({ node }) {
+       const container = h("div.notification-container", {id: node.id,});
+
+       let adaptiveCard = createAdaptiveCardInstance(node.id);
+       adaptiveCard.parse(node.view);
+       // Render the card to an HTML element and append to DOM
+       container.append(adaptiveCard.render());
+
+       if (node.isDeletable) {
+         container.append(
+         h("button.btn.delete", { onclick: deleteHandler }, "Delete"));
+       }
+
+     return container

}
```

Now if you go over to your browser you should see at least one Notification view that is rendered. Remember you may need to [refresh your OAuth 2 token](Quick-Start-Sending-and-Retrieving-Smart-Notifications#retrieving-a-workgrid-smart-notification) if your credentials have expired.

Now that we have the rendering function in place we can proceed to handling notification interactivity.

## Notification Interactivity Handling

In order for Smart Notifications in Workgrid to function properly they need to communicate with our api to carry out actions such as:

- View additional Notification content
- Submit content from a Notification
- Delete a Notification

We now have to implement an event handler so a Notification will properly render based on an action undertaken. Here is the code of the `createAdaptiveCardInstance` to implement the event handler:

```js
// Set the adaptive card's event handlers. onExecuteAction is invoked
// whenever an action is clicked in the card
adaptiveCard.onExecuteAction = async function (action) {
  // Action.type is returning undefined. For now use direct path
  if (action._propertyBag.type === "Action.ShowCard") {
    const modalContent = document.getElementsByClassName("modal-content")[0];
    // Render the card, associated to the action, to an HTML element and append to DOM
    modalContent.innerHTML = "";
    modalContent.append(action.card.render());
    // Display the Modal
    modalContainer.style.display = "block";
  } else if (action._propertyBag.type === "Action.OpenUrl") {
    modalContainer.style.display = "none";
    window.open(action.url);
  } else if (action._propertyBag.type === "Action.Submit") {
    // Hide the Modal
    modalContainer.style.display = "none";
    if (action.data) {
      await submitActionHandler(notificationId, action.data);
    }
  }
};
```

Place this code inside the body of the `adaptiveCard.onExecuteAction` function as shown below:

```udiff
       adaptiveCard.onExecuteAction = async function (action) {

+       if (action._propertyBag.type === "Action.ShowCard") {
+         const modalContent = document.getElementsByClassName("modal-content")[0];
+         // Render the card, associated to the action, to an HTML element and append to DOM
+         modalContent.innerHTML = "";
+         modalContent.append(action.card.render());
+         // Display the Modal
+         modalContainer.style.display = "block";
+       } else if (action._propertyBag.type === "Action.OpenUrl") {
+         modalContainer.style.display = "none";
+         window.open(action.url);
+       } else if (action._propertyBag.type === "Action.Submit") {
+       // Hide the Modal
+         modalContainer.style.display = "none";
+         if (action.data) {
+             await submitActionHandler(notificationId, action.data);
+         }
+       }

      }
```

This part is a bit complicated, but we'll walk through it. First let's discuss the `Action.ShowCard`. The `Action.ShowCard` type is triggered when clicking on the `Detail` button. Depending on the [ShowCard Config](https://learn.microsoft.com/en-us/adaptive-cards/rendering-cards/host-config#showcardconfig) this either triggers a modal window to be displayed with the additional notification information rendered or the additional notification information is rendered inline.

#### Modal

[[assets/notification-detail-modal.png|alt=modal]]

#### Inline

[[assets/notification-detail-inline.png|alt=inline]]

Next we handle the `Action.OpenUrl` which simply opens up the url in a new window. Finally we handle the `Action.Submit`. In this case the handler (the function named `submitActionHandler`) is making an API call to our endpoint to "action" that notification as you learned in the [Quick Start Actioning and Processing Smart Notifications](Quick-Start-Actioning-and-Processing-Smart-Notifications) tutorial. If the API call is successful it invokes the `removeNotificationCallback` which would remove that notification from your view.

Congratulations! You have just built your first Smart Notification renderer. There are many more component types, and nuances to building a production-ready renderer. Please visit our documentation [here]() for all our component types and their properties.
