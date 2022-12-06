# Quick Start

Welcome to our quick start guide on rendering JSON-based Microapps. This page will give you an introduction to how you can begin rendering Microapps in your client.

# You will learn

- The major structural components of a JSON-based Microapp
- How to render a JSON-based Microapp View

# Prerequisites

- You have completed [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications)
- You have a modern browser such as Chrome or Firefox available on your device
- You have familiarity with JavaScript and the HTML Document Object Model (DOM)
- You have access to a `git` client in which to clone a repository to your local device
- You have access to a text editor to edit HTML and JavaScript
- A Workshop app has been installed in your Workgrid Space with the JSON-based Microapp component enabled

# Before We Start

In writing this quick start tutorial our goal is to focus on the Microapp concepts that are important to learn and not get bogged down on how we explicitly render the components. For this reason we're avoiding popular UI libraries and frameworks like Angular and React. Similarly, we're also avoiding using low-level JavaScript APIs (e.g. [createElement](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement) and [createTextNode](https://developer.mozilla.org/en-US/docs/Web/API/Document/createTextNode)) to facilitate element creation as that'll distract from the learning objective.

In this tutorial we'll be using a library called [hyperscript](https://github.com/hyperhype/hyperscript) to facilitate the creation of HTML DOM elements. It provides just enough abstraction to not create a distraction and keep our focus on learning Microapp concepts.

# Environment Setup

Now open a terminal on your device. Before we can proceed we need to make sure you still have your environment variables configured that were used in the prerequisite tutorial:

```shell
$ env | grep WORKGRID_
WORKGRID_USERNAME=<OMITTED
WORKGRID_COMPANY_CODE=<OMITTED
WORKGRID_APP_CLIENT_ACCESS_TOKEN=<OMITTED
WORKGRID_SPACE_ID=<OMITTED
WORKGRID_USER_CLIENT_ID=<OMITTED
WORKGRID_USER_CLIENT_SECRET=<OMITTED
```

If these variables are not set please revisit our [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications) to set them up.

# Structural Components of a JSON-based Microapp

The best way to understand the structural components of a Microapp is to fetch the list of installed Microapps for your user from our API.

Run the following `curl` command in your terminal to retrieve your list of installed JSON-based Microapps. Remember you may need to:

- [refresh your OAuth 2 token](Quick-Start-Sending-and-Retrieving-Smart-Notifications#retrieving-a-workgrid-smart-notification) if your credentials have expired.
- Install [jq](https://stedolan.github.io/jq/) as this is used to format our GraphQL queries

```shell
jq -cn '
  {
    query: $query,
    variables: {
      spaceId: $spaceId
    }
  }' \
  --arg query '
  query appsQuery($spaceId: ID!) {
    me {
        space(spaceId: $spaceId) {
            id,
            apps {
                edges {
                    node {
                            entrypoint,
                            title
                    }
                },
                pageInfo {
                    hasNextPage
                }

            }
        }
    }
  }
' \
 --arg spaceId "${WORKGRID_SPACE_ID}" \
 | curl \
  --request POST "https://${WORKGRID_COMPANY_CODE}.workgrid.com/graphql" \
 --header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
 --header "Content-Type: application/json" \
 --data @- \
 | jq -r '.'
```

You should get a response like this:

```json
{
  "data": {
    "me": {
      "space": {
        "id": "17dacf8d-ee8d-45ff-9d6b-f984e789c4e3",
        "apps": {
          "edges": [
            {
              "node": {
                "entrypoint": "641c8a9d-466c-41e2-bf2a-c3031c6d1bce",
                "title": "Title of app - Timeplanner"
              }
            }
          ],
          "pageInfo": {
            "hasNextPage": false
          }
        }
      }
    }
  }
}
```

## JSON-based Microapp properties

JSON-based Microapps have a couple of properties that are of particular importance when rendering. Not all are discussed here, but we will call a few out that will be part of the renderer in this tutorial. See the inline comments in the JSON sample below:

```js
{
  "data": {
    "me": {
      "space": {
        "id": "17dacf8d-ee8d-45ff-9d6b-f984e789c4e3",
        "apps": {
          "edges": [
            {
              "node": {
                 /* Entrypoint is used to render the initial view of the app */
                "entrypoint": "641c8a9d-466c-41e2-bf2a-c3031c6d1bce",
                 /* Title is the name of the JSON-based microapp */
                "title": "Title of app - Timeplanner"
              }
            }
          ],
          "pageInfo": {
            "hasNextPage": false
          }
        }
      }
    }
  }
}
```

## Obtain a specific JSON-based Microapp view

Now that we have a list of microapps and their initial entrypoint views, we can take those entrypoints and use them to render the apps' content. This can be done by executing a query similar to the one seen below.

```shell
jq -cn '
  {
    query: $query,
    variables: {
      spaceId: $spaceId,
      entrypoint: $entrypoint
    }
  }' \
  --arg query '
  query myAppView($spaceId: ID!, $entrypoint: String!, $data: JSONObject) {
    me {
        space(spaceId: $spaceId) {
            appView(entrypoint: $entrypoint, data: $data) {
                view
            }
        }
    }
  }
' \
 --arg spaceId "${WORKGRID_SPACE_ID}" \
 --arg entrypoint "641c8a9d-466c-41e2-bf2a-c3031c6d1bce" \
 | curl \
  --request POST "https://${WORKGRID_COMPANY_CODE}.workgrid.com/graphql" \
 --header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
 --header "Content-Type: application/json" \
 --data @- \
 | jq -r '.'
```

You should get a response like this:

```json
{
  "data": {
    "me": {
      "space": {
        "appView": {
          "view": {
            "type": "AdaptiveCard",
            "body": [
              {
                "type": "ColumnSet",
                "columns": [
                  {
                    "type": "Column",
                    "items": [
                      {
                        "type": "ColumnSet",
                        "columns": [
                          {
                            "type": "Column",
                            "width": "auto",
                            "items": [
                              {
                                "type": "Image",
                                "url": "https://img.icons8.com/material-outlined/512/ticket.png",
                                "width": "18px",
                                "height": "18px",
                                "horizontalAlignment": "right"
                              }
                            ]
                          },
                          {
                            "type": "Column",
                            "items": [
                              {
                                "type": "TextBlock",
                                "size": "Small",
                                "text": "Ticketing"
                              }
                            ],
                            "width": "stretch"
                          }
                        ]
                      }
                    ],
                    "width": "stretch"
                  },
                  {
                    "type": "Column",
                    "items": [
                      {
                        "type": "RichTextBlock",
                        "horizontalAlignment": "right",
                        "inlines": [
                          {
                            "type": "TextRun",
                            "size": "Small",
                            "text": "See all",
                            "selectAction": {
                              "type": "Action.Execute",
                              "title": "seeAll",
                              "id": "343c980a-9332-4c49-8c15-fa8b97e47e37"
                            }
                          }
                        ]
                      }
                    ],
                    "width": "stretch"
                  }
                ]
              },
              {
                "type": "Table",
                "firstRowAsHeader": false,
                "showGridLines": false,
                "columns": [
                  {
                    "width": 1
                  },
                  {
                    "width": 8
                  },
                  {
                    "width": 3
                  },
                  {
                    "width": 1
                  }
                ],
                "rows": [
                  {
                    "type": "TableRow",
                    "cells": [
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Center",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "Image",
                            "url": "https://img.icons8.com/material-outlined/512/password1.png",
                            "width": "25px",
                            "height": "25px",
                            "backgroundColor": "g"
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "items": [
                          {
                            "type": "Container",
                            "items": [
                              {
                                "type": "TextBlock",
                                "size": "Small",
                                "weight": "Bolder",
                                "text": "Reset phone password",
                                "separator": true
                              },
                              {
                                "type": "TextBlock",
                                "size": "Small",
                                "text": "INC-12389 IT Helpdesk",
                                "spacing": "Small",
                                "weight": "Lighter"
                              }
                            ]
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Right",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "TextBlock",
                            "size": "Small",
                            "text": "Completed",
                            "spacing": "Small",
                            "style": "default",
                            "weight": "Lighter",
                            "isSubtle": true
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "items": [
                          {
                            "type": "Image",
                            "size": "Small",
                            "url": "https://img.icons8.com/material-outlined/512/checkmark--v1.png",
                            "width": "12px",
                            "height": "12px"
                          }
                        ],
                        "horizontalAlignment": "Center",
                        "verticalContentAlignment": "Center"
                      }
                    ]
                  },
                  {
                    "type": "TableRow",
                    "cells": [
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Center",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "Image",
                            "url": "https://img.icons8.com/material-outlined/512/manager.png",
                            "width": "25px",
                            "height": "25px",
                            "backgroundColor": "g"
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "items": [
                          {
                            "type": "Container",
                            "items": [
                              {
                                "type": "TextBlock",
                                "size": "Small",
                                "weight": "Bolder",
                                "text": "New hire"
                              },
                              {
                                "type": "TextBlock",
                                "size": "Small",
                                "text": "INC-12964 Change Management",
                                "spacing": "Small",
                                "weight": "Lighter"
                              }
                            ]
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Right",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "TextBlock",
                            "size": "Small",
                            "text": "In Progress",
                            "spacing": "Small",
                            "isSubtle": true,
                            "weight": "Lighter"
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Center",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "Image",
                            "url": "https://img.icons8.com/material-outlined/512/loading-bar.png",
                            "width": "12px",
                            "height": "12px"
                          }
                        ]
                      }
                    ]
                  },
                  {
                    "type": "TableRow",
                    "cells": [
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Center",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "Image",
                            "url": "https://img.icons8.com/material-outlined/512/manager.png",
                            "width": "25px",
                            "height": "25px",
                            "backgroundColor": "g"
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "items": [
                          {
                            "type": "Container",
                            "separator": true,
                            "items": [
                              {
                                "type": "TextBlock",
                                "size": "Small",
                                "weight": "Bolder",
                                "text": "New hire"
                              },
                              {
                                "type": "TextBlock",
                                "size": "Small",
                                "text": "INC-12962 Change Management",
                                "spacing": "Small"
                              }
                            ]
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Right",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "TextBlock",
                            "size": "Small",
                            "text": "Pending",
                            "spacing": "Small",
                            "isSubtle": true,
                            "weight": "Lighter"
                          }
                        ]
                      },
                      {
                        "type": "TableCell",
                        "horizontalAlignment": "Center",
                        "verticalContentAlignment": "Center",
                        "items": [
                          {
                            "type": "Image",
                            "url": "https://img.icons8.com/material-outlined/512/loading.png",
                            "width": "12px",
                            "height": "12px"
                          }
                        ]
                      }
                    ]
                  }
                ]
              }
            ],
            "actions": [
              {
                "type": "Action.Execute",
                "title": "Create Ticket",
                "verb": "viewNewTicket",
                "id": "62cf2e60-4bb5-423a-ad95-e842eba69433"
              }
            ],
            "$schema": "http://adaptivecards.io/schemas/adaptive-card.json",
            "version": "1.5"
          }
        }
      }
    }
  }
}
```

# Rendering a JSON-based Microapp

For the remainder of this tutorial we will be building our renderer. When we finish this section, our renderer will produce a view that looks similar to this (although the number and types of microapps may be different for you):

[[assets/quick-start-json-based-microapp-renderer-initial-view.png|alt=Microapp View]]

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
cd headless-documentation/quick-start-json-based-microapp-renderer
```

There are two files in this folder: `index-start.html` and `index-complete.html`. We will be starting
with `index-start.html` to build our renderer. If you have any trouble along the way refer to the `index-complete.html`
file as it represents the completed tutorial. Now open the `index-start.html` file in your text editor as well as a
browser.

Before we get to building our renderer we will touch on a few items in this HTML file that will help set the stage for
the builder. First and foremost we have a few constants to set namely your `WORKGRID_COMPANY_CODE`, `WORKGRID_SPACE_ID`,
and `WORKGRID_USER_TOKEN`. They are grouped together like this in the file:

```js
const WORKGRID_COMPANY_CODE = "<company-code>";
const WORKGRID_SPACE_ID = "<space-id>";
const WORKGRID_USER_TOKEN = "<user-token>";
```

Due to CORS ([Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)) we cannot
dynamically fetch the user token so you will have to periodically resort to the `curl` commands from
the [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications)
tutorial to get a token and update the `WORKGRID_USER_TOKEN` constant.

Near the bottom of the file you will find a function named `retrieveMicroapps`. This function will fetch the currently installed microapps for the user. Further up in the HTML file you will find two functions named `renderMicroapp` and `createAdaptiveCardInstance` as shown below:

```js
async function renderMicroapp({ node }) {}
```

```js
function createAdaptiveCardInstance() {
  // Create an AdaptiveCard instance
  let adaptiveCard = new AdaptiveCards.AdaptiveCard();
  // Host Config defines the style and behavior of a card
  adaptiveCard.hostConfig = new AdaptiveCards.HostConfig({
    fontFamily: "Segoe UI, Helvetica Neue, sans-serif",
    actions: {
      maxActions: 6,
      actionsOrientation: "vertical",
      actionAlignment: "stretch",
    },
  });

  // Set the adaptive card's event handlers. onExecuteAction is invoked
  // whenever an action is clicked in the card
  adaptiveCard.onExecuteAction = async function (action) {};

  return adaptiveCard;
}
```

This is where most of the code will go to create our renderer.

## Microapp Rendering function

The `renderMicroapp` is where we will accomplish two major tasks. The first will be to create a `microapp` element and insert it into the DOM. The second will be to obtain the relevant microapp view and render the content

Here is the code of the `renderMicroapp` function to implement these two tasks:

```js
const container = h("div.microapp-container");
output.append(container);

// Load the applicable Microapp view
container.innerHTML = "...Loading Microapp view";
const microappView = await retrieveMicroappView(node.entrypoint);
let adaptiveCard = createAdaptiveCardInstance();
adaptiveCard.parse(microappView);
// Render the card to an HTML element:
const renderedCard = adaptiveCard.render();
container.innerHTML = "";
container.append(renderedCard);
```

Here we use the `h` function to create an `microapp` DOM element. We add the element to the `output` DOM element using the [append](https://developer.mozilla.org/en-US/docs/Web/API/Element/append) function. Next we can obtain the microapp view to be rendered and append the view to the `microapp` DOM element.

Place this code inside the body of the `renderMicroapp` function as shown below:

```udiff
       renderMicroapp({ node }) {
+        const container = h("div.microapp-container");
+
+        container.innerHTML = "...Loading Microapp view";
+        const microappView = await retrieveMicroappView(node.entrypoint);
+        let adaptiveCard = createAdaptiveCardInstance();
+        adaptiveCard.parse(microappView);
+        // Render the card to an HTML element:
+        const renderedCard = adaptiveCard.render();
+        container.innerHTML = "";
+        container.append(renderedCard);
      }
```

Now if you go over to your browser you should see at least one Microapp view that is rendered. Remember you may need to [refresh your OAuth 2 token](Quick-Start-Sending-and-Retrieving-Smart-Notifications#retrieving-a-workgrid-smart-notification) if your credentials have expired.

Now that we have the rendering function in place we can proceed to handling microapp interactivity.

## Microapp Interactivity Handling

In order for JSON-based Microapps in Workgrid to function properly they need to communicate with our api to carry out actions such as:

- Navigation to another Microapp View
- Submit content from a Microapp View

We now have to implement an event handler so a Microapp view will properly render based on an action undertaken. Here is the code of the `createAdaptiveCardInstance` to implement the event handler:

```js
adaptiveCard.onExecuteAction = async function (action) {
  // Action.type is returning undefined. For now use direct path
  if (
    action._propertyBag.type === "Action.Execute" ||
    action._propertyBag.type === "Action.Submit"
  ) {
    // Obtain the closet microapp container
    const container = action.parent.renderedElement.closest(
      ".microapp-container"
    );

    // Load the applicable Microapp view
    container.innerHTML = "...Loading Microapp view";
    const view = await retrieveMicroappView(action.id, action.data);
    adaptiveCard.parse(view);

    //  Render the card to an HTML element:
    const renderedMicroappView = adaptiveCard.render();
    container.innerHTML = "";
    container.append(renderedMicroappView);
  }
};
```

Here we obtain the `microapp` DOM element based on the triggered action. We make a request to obtain the microapp view to be rendered based on the attributes associated to the [action](https://adaptivecards.io/explorer/Action.Submit.html)

Place this code inside the body of the `adaptiveCard.onExecuteAction` function as shown below:

```udiff
       adaptiveCard.onExecuteAction = async function (action) {
+        // Action.type is returning undefined. For now use direct path
+       if ( action._propertyBag.type === "Action.Execute" ||
+            action._propertyBag.type === "Action.Submit" )
+       {
+             // Obtain the closet microapp container
+             const container = action.parent.renderedElement.closest(
+               ".microapp-container");
+
+             // Load the applicable Microapp view
+             container.innerHTML = "...Loading Microapp view";
+             const view = await retrieveMicroappView(action.id, action.data);
+             adaptiveCard.parse(view);
+
+             //  Render the card to an HTML element:
+             const renderedMicroappView = adaptiveCard.render();
+             container.innerHTML = "";
+             container.append(renderedMicroappView);
  }
```

Now if you go over to your browser, click on action button within the view, you should see a new Microapp view rendered. Remember you may need to [refresh your OAuth 2 token](Quick-Start-Sending-and-Retrieving-Smart-Notifications#retrieving-a-workgrid-smart-notification) if your credentials have expired.

Congratulations! You have just built your first JSON-based Microapp renderer.
