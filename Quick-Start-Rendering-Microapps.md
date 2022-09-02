# Quick Start

Welcome to our quick start guide on rendering Microapps. This page will give you an introduction to how you can begin to
render Microapps in your client.

# You will learn

- About the major structural components of a Microapp
- How to render a Microapp Summary
- How to render a Microapp Detail

# Prerequisites

- You have
  completed [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications)
- You have a modern browser such as Chrome or Firefox available on your device
- You have familiarity with JavaScript and the HTML Document Object Model (DOM)
- You have access to a `git` client in which to clone a repository to your local device
- You have access to a text editor to edit HTML and JavaScript
- An app has been installed in your Workgrid Space with the Microapp component enabled

# Before We Start

In writing this quick start tutorial our goal is to focus on the Microapp concepts that are important to learn and not
get bogged down on how we explicitly render the components. For this reason we're avoiding popular UI libraries and
frameworks like Angular and React. Similarly, we're also avoiding using low-level JavaScript APIs (
e.g. [createElement](https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement)
and [createTextNode](https://developer.mozilla.org/en-US/docs/Web/API/Document/createTextNode)) to facilitate element
creation as that'll distract from the learning objective.

In this tutorial we'll be using a library called [hyperscript](https://github.com/hyperhype/hyperscript) to facilitate
the creation of HTML DOM elements. It provides just enough abstraction to not create a distraction and keep our focus on
learning Microapp concepts.

# Environment Setup

Now open a terminal on your device. Before we can proceed we need to make sure you still have your environment variables
configured that were used in the prerequisite tutorial:

```shell
$ env | grep WORKGRID_
WORKGRID_USERNAME=<OMITTED>
WORKGRID_COMPANY_CODE=<OMITTED>
WORKGRID_APP_CLIENT_ACCESS_TOKEN=<OMITTED>
WORKGRID_SPACE_ID=<OMITTED>
WORKGRID_USER_CLIENT_ID=<OMITTED>
WORKGRID_USER_CLIENT_SECRET=<OMITTED>
```

If these variables are not set please revisit
our [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications) to
set them up.

# Structural Components of a Microapp

The best way to understand the structure components of a Microapp is to fetch the list of installed Microapps for your user from our API.

Run the following `curl` command in your terminal to retrieve your list of installed Microapps. Remember you may need to
[refresh your OAuth 2 token](Quick-Start-Sending-and-Retrieving-Smart-Notifications#retrieving-a-workgrid-smart-notification) if your credentials have expired.

```shell
curl --request GET \
     --url "https://${WORKGRID_COMPANY_CODE}.workgrid.com/v1/microapps" \
     --header "Authorization: Bearer ${WORKGRID_USER_TOKEN}" \
     --header "x-workgrid-space: ${WORKGRID_SPACE_ID}"
```

You should get a response like this:

```json
{
  "status": "success",
  "data": {
    "apps": [
      {
        "title": "Template (v1)",
        "configuration": {
          "allowDetailExpand": true,
          "contact": {
            "link": "mailto:developers@workgrid.com"
          },
          "securityOptions": [
            "allow-forms",
            "allow-scripts"
          ],
          "domainWhitelist": []
        },
        "iconUrl": "https://template-v1.workgrid-apps-dev.com/icon.png",
        "url": "https://template-v1.workgrid-apps-dev.com",
        "id": "a9f952f3-24df-409f-b85e-7ba2491b7389",
        "appId": "a9f952f3-24df-409f-b85e-7ba2491b7389"
      }
    ]
  }
}
```

## Microapp properties

Microapps have a couple of properties that are of particular importance when rendering. Not all are discussed here, but we will call a few out that will be part of the renderer in this
tutorial. See the inline comments in the JSON sample below:

```js
{
  "status": "success",
  "data": {
    "apps": [
      {
        "title": "Template (v1)",
        "configuration": {
          "allowDetailExpand": true,
          "contact": {
            "link": "mailto:developers@workgrid.com"
          },

          /* This configuration is provided to the `sandbox` attribute of the `iframe` element (https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#attr-sandbox) */
          "securityOptions": [
            "allow-forms",
            "allow-scripts"
          ],
          "domainWhitelist": []
        },
        "iconUrl": "https://template-v1.workgrid-apps-dev.com/icon.png",

        /* URL that's used as the `src` attribute of the `iframe` element (https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#attr-src) */
        "url": "https://template-v1.workgrid-apps-dev.com",

        /* A globally unique identifier that represents this app */
        "id": "a9f952f3-24df-409f-b85e-7ba2491b7389",
        "appId": "a9f952f3-24df-409f-b85e-7ba2491b7389"
      }
    ]
  }
}
```

All other properties such as the `title`, `iconUrl` and `contact` would typically be used in scenarios where the app may not be rendering properly and we want to provide a way for the end-user to know which Microapp it is and how to contact the developer.

# Rendering a Microapp Summary

For the remainder of this tutorial we will be building our renderer. When we are complete with this section our renderer
will produce a view that looks similar to this (although the number and types of microapps may be different for you):

[[assets/quick-start-microapp-renderer-summary.png|alt=Microapp Summary]]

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
cd headless-documentation/quick-start-microapp-renderer
```

There are two files in this folder: `index-start.html` and `index-complete.html`. We will be starting
with `index-start.html` to build our renderer. If you have any trouble along the way refer to the `index-complete.html`
file as it represents the completed tutorial. Now open the `index-start.html` file in your text editor as well as a
browser.

Before we get to building our renderer we will touch on a few items in this HTML file that will help set the stage for
the builder. First and foremost we have a few constants to set namely your `WORKGRID_COMPANY_CODE`, `WORKGRID_SPACE_ID`,
and `WORKGRID_USER_TOKEN`. They are grouped together like this in the file:

```js
  const WORKGRID_COMPANY_CODE = '<company-code>'
  const WORKGRID_SPACE_ID = '<space-id>'
  const WORKGRID_USER_TOKEN = '<user-token>'
```

Due to CORS ([Cross-Origin Resource Sharing](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)) we cannot
dynamically fetch the user token so you will have to periodically resort to the `curl` commands from
the [Quick Start:Sending and Retrieving Smart Notifications](Quick-Start-Sending-and-Retrieving-Smart-Notifications)
tutorial to get a token and update the `WORKGRID_USER_TOKEN` constant.

Near the bottom of the file you will find a function named `retrieveMicroapps`. This function will fetch the currently installed microapps for the user. Further up in the HTML file you will find a function named `createMicroappRenderer` as shown below:

```js
function createMicroappRenderer(summaryContainer, detailContainer, {companyCode, spaceId, userToken}) {
  const framesBySource = new WeakMap()
  const microappsBySource = new WeakMap()

  function renderMicroapp(microapp) {
  }

  return microapp => renderMicroapp(microapp)
}
```

This is where most of the code will go to create our renderer. By the end of this tutorial this function will properly set up `iframe`s. This includes the necessary communication between the parent page and each microapp that exists in an `iframe`.

## Workgrid Courier Setup

In order for Microapps in Workgrid to function properly they need to communicate with the parent. Workgrid has created an abstraction for this communication through two SDKs, `@workgrid/microapp` and `@workgrid/courier`. For the purposes of this tutorial we will be working with the `@workgrid/courier` SDK to properly respond to events that are initiated by the Microapps. In this tutorial we have imported the `@workgrid/courier` SDK as shown on line 35:

```js
import Courier from 'https://cdn.skypack.dev/@workgrid/courier'
```

We will now instantiate an instance of `Courier` that will be shared amongst all Microapps. Instantiating an instance of `Courier` is shown below:

```js
const courier = new Courier({id: 'workgrid'})
```

Place this code below the `microappsBySource` map:

```udiff
      const framesBySource = new WeakMap()
      const microappsBySource = new WeakMap()

+     const courier = new Courier({id: 'workgrid'})
+
```

## Microapp Rendering function

The `renderMicroapp` is where we will accomplish two major tasks. The first will be to create an `iframe` element and insert it into the DOM. The second will be to register this frame with an instance of `Courier` so message handling between the host page and the frames is configured appropriately.

Here is the code of the `renderMicroapp` function to implement these two tasks:

```js
      const frame = h('iframe.microapp-container', {
        id: `${SUMMARY_ID_PREFIX}${microapp.id}`,
        style: 'display: none',
        src: microapp.url,
        sandbox: buildSecurityOptions(microapp)
      })

      summaryContainer.append(frame)
      courier.register(frame)

      framesBySource.set(frame.contentWindow, frame)
      microappsBySource.set(frame.contentWindow, microapp)
```

Here we use the `h` function to create an `iframe` DOM element. We initially provide the element with a `style` of `display: none` as we typically do not display the frame to the user until the app is ready. We also specify the `id` of the element to be that `microapp.id` so we can easily find the frame later. We then add the element to the `summaryContainer` using the [append](https://developer.mozilla.org/en-US/docs/Web/API/Element/append) function. Once we have added the node to the DOM we can register it with our instance of `Courier`. Finally, as part of processing events, which we will implement below, we use two `WeakMap`s to store a reference of the frame's `contentWindow` to the `frame` itself and the `microapp`. Place this code inside the body of the `renderMicroapp` function as shown below:

```udiff
       function renderMicroapp(microapp) {
+        const frame = h('iframe.microapp-container', {
+          id: `${SUMMARY_ID_PREFIX}${microapp.id}`,
+          style: 'display: none',
+          src: microapp.url,
+          sandbox: buildSecurityOptions(microapp)
+        })
+
+        summaryContainer.append(frame)
+        courier.register(frame)
+
+        framesBySource.set(frame.contentWindow, frame)
+        microappsBySource.set(frame.contentWindow, microapp)
       }
```

We will have one more function to implement, `buildSecurityOptions`. `iframe`s have a `sandbox` attribute that allows one to specify what can be done inside the frame. This implements a security best practice by ensuring the `iframe` only has access to the capabilities that are necessary for the application to function. When a user installs a custom app in Workgrid they can provide the list of `sandbox` capabilities their frame requires. This is returned in the `configuration.securityOptions` attribute as shown in the API response above. For more information on the `sandbox` at MDN [here](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#attr-sandbox). The code to construct these options is shown below:

```js
    function buildSecurityOptions(microapp) {
      return ['allow-scripts', 'allow-same-origin', ...microapp.configuration.securityOptions].join(' ')
    }
```

We append two options by default as it is expected that all frames will require these two. We then add the ones specified in the configuration. Place this code above the `createMicroappRenderer` function as shown below:

```udiff
+    function buildSecurityOptions(microapp) {
+      return ['allow-scripts', 'allow-same-origin', ...microapp.configuration.securityOptions].join(' ')
+    }
+
     /*
     We create an "instance" of a render so all items being rendered have access to the properties
```

Finally we need to add the `SUMMARY_ID_PREFIX` which is defined below:

```js
      const SUMMARY_ID_PREFIX = 'app-'
```

Place this code above the `renderMicroapp` function as shown below:

```udiff
      const courier = new Courier({id: 'workgrid'})

+      const SUMMARY_ID_PREFIX = 'app-'

       function renderMicroapp(microapp) {
```

Now that we have the rendering function in place we can proceed to implement the events using the instance of `Courier` we created.

## Workgrid Courier Event Handling

In order for Microapps in Workgrid to function properly they need to communicate with the parent to carry out actions such as:
* Retrieving and refreshing an authentication token
* Setting the size of the frame
* Showing a detail view
* Hiding a detail view

We now have to implement three event handlers so a Microapp summary will properly render: `ready`, `setSize` and `refreshToken`. The `ready` event signals that the Microapp has successfully initialized and is ready to be displayed to the user. Here is the code to implement the `ready` event handler:

```js
      courier.on('ready', event => {
        const frame = framesBySource.get(event.source)

        frame.style.display = 'block';
      })
```

This code fetches the `iframe` DOM element by the `event.source` (which is the `contentWindow` where the event originated) and sets the `display` style to `block`. This will make the `iframe` DOM element visible on the page. Place this code below the closing bracket of the `renderMicroapp` function:

```udiff
       function renderMicroapp(microapp) {
       }

+      courier.on('ready', event => {
+        const frame = framesBySource.get(event.source)
+
+        frame.style.display = 'block';
+      })
```

The next event that we need a handler for is the `setSize` event. The `setSize` event signals that the Microapp expects to be a certain size and our handler needs to size that `iframe` DOM element to match. Here is the code to implement the `setSize` handler:

```js
      courier.on('setSize', event => {
        const frame = framesBySource.get(event.source)

        frame.style.height = `${event.data.payload.height}px`
      })
```

This code fetches the `iframe` DOM element for this Microapp and sets the `height` property to the height specified in the event. A Microapp may send this event at any time but most commonly it is sent immediately after the app has indicated that it is ready. Place this code below the `ready` event handler that we created in the previous step:

```udiff
         frame.style.display = 'block';
       })

+      courier.on('setSize', event => {
+        const frame = framesBySource.get(event.source)
+
+        frame.style.height = `${event.data.payload.height}px`
+      })
```

The last event that we need a handler for to support rendering a Microapp summary is the `refreshToken` event. Most Microapps need to make secure calls to their endpoints. Traditional authentication mechanisms do not work in an `iframe` in most cases. Workgrid has implemented a model where a Microapp can ask for a token that can be used to make requests to its endpoints. The `refreshToken` event is fired when the app requests this token. Here is the code to implement the `refreshToken` handler:

```js
      courier.on('refreshToken', async event => {
        const microapp = microappsBySource.get(event.source)

        return getMicroappToken(companyCode, spaceId, userToken, {...event.data.payload, appId: microapp.id});
      })
```

Place this code below the `setSize` event handler that we created in the previous step:

```udiff
         frame.style.height = `${event.data.payload.height}px`
       })

+      courier.on('refreshToken', async event => {
+        const microapp = microappsBySource.get(event.source)
+
+        return getMicroappToken(companyCode, spaceId, userToken, {...event.data.payload, appId: microapp.id});
+      })
```

Now we need to implement the `getMicroappToken` function that will fetch the authentication token that is specific to this Microapp. The function will make a `POST` call to the `/v1/microapp/tokens` endpoint providing the unique app id as part of the request body. Workgrid will then respond with an access token that is specific to this Microapp. It should not be shared with any Microapps that it is not associated with.  The code for this function is below:

```js
    async function getMicroappToken(companyCode, spaceId, userToken, payload) {
      const response = await fetch(`https://${companyCode}.workgrid.com/v1/microapp/tokens`, {
        method: 'post',
        headers: {
          Authorization: `Bearer ${userToken}`,
          'x-workgrid-space': spaceId,
          'Content-Type': 'application/json'
        },
        body: JSON.stringify(payload)
      })

      if (!response.ok) {
        throw new Error('Request was unsuccessful')
      }

      const data = await response.json()

      return data?.data.token
    }
```

Place this code below the `import Courier` statement as shown below:

```udiff
     import Courier from 'https://cdn.skypack.dev/@workgrid/courier'

+    async function getMicroappToken(companyCode, spaceId, userToken, payload) {
+      const response = await fetch(`https://${companyCode}.workgrid.com/v1/microapp/tokens`, {
+        method: 'post',
+        headers: {
+          Authorization: `Bearer ${userToken}`,
+          'x-workgrid-space': spaceId,
+          'Content-Type': 'application/json'
+        },
+        body: JSON.stringify(payload)
+      })
+
+      if (!response.ok) {
+        throw new Error('Request was unsuccessful')
+      }
+
+      const data = await response.json()
+
+      return data?.data.token
+    }
+
```

Now if you go over to your browser you should see at least one Microapp summary that is rendered. Remember you may need to [refresh your OAuth 2 token](Quick-Start-Sending-and-Retrieving-Smart-Notifications#retrieving-a-workgrid-smart-notification) if your credentials have expired.

### Optional Error Handling

The `Courier` will also fire `error` events in case there is a breakdown of communication between the parent and the `iframe`. For the purposes of this tutorial we will log the error to the `console` but in a production system you may want to capture these in a manner that is appropriate for your system. The code for the error handler is shown below:

```js
      courier.on('error', error => {
        console.log('error', error)
      })
```

Place this code below the `refreshToken` event handler that we created in the previous step:

```udiff
       })

+      courier.on('error', error => {
+        console.log('error', error)
+      })
+
       return microapp => renderMicroapp(microapp)
```

# Rendering a Microapp Detail

Rendering a Microapp detail requires us to implement two additional event handlers in our instance of `Courier`. The events are the `showDetail` and the `hideDetial` methods. For this portion of the tutorial we will operate under the assumption that we only want to show a single Microapp detail at any given time. Your requirements may differ but that context is important to the implementation of the handlers below. In Workgrid the detail of a Microapp is another instance of the Microapp loaded with a different URL as provided by the app in the `showDetail` event. This means that all the infrastructure that we built to show the summary of a Microapp applies here with a few minor adjustments.

## Implementing the `showDetail` Event

The code for the `showDetail` event is shown below:

```js
      courier.on('showDetail', event => {
        const microapp = microappsBySource.get(event.source)

        const microappDetailIsNotRendered = appId => detailContainer.querySelector(`#${DETAIL_ID_PREFIX}${appId}`) == null

        if (microappDetailIsNotRendered(microapp.id)) {
          const detailFrame = h('iframe', {
            id: `${DETAIL_ID_PREFIX}${microapp.id}`,
            style: 'display: none;',
            width: '100%',
            height: '100%',
            src: event.data.payload.url,
            sandbox: buildSecurityOptions(microapp)
          })

          const existingDetail = detailContainer.querySelector('iframe')

          if (existingDetail) {
            const detailFrame = framesBySource.get(existingDetail.contentWindow)
            courier.unregister(detailFrame)
            detailContainer.replaceChildren()
          }

          detailContainer.append(detailFrame)

          courier.register(detailFrame)

          framesBySource.set(detailFrame.contentWindow, detailFrame)
          microappsBySource.set(detailFrame.contentWindow, microapp)
        }
      })
```

First, this function looks up the `microapp` information based on the `event.source`. It then has an optimization to skip the rendering of the detail if the detail has already been rendered. If the detail needs to be rendered we go through a flow that is very similar to the `renderMicroapp` function we implemented above with a few differences worth highlighting. First, the unique identifier for the frame has a different prefix, `DETAIL_ID_PREFIX`. This is because we need to distinguish the detail frame from the summary frame for the same app. You will see below why this is important. The `src` of the frame is provided as part of the payload of the event. The final difference between this function and the `renderMicroapp` function is that we need to clean up the existing detail if it exists. We unregister it from the `Courier` instance and use the `replaceChildren` method of the `detailContainer` to remove the frame. As mentioned above we only allow a single detail to be rendered at a time and this enforces that constraint.

Place this code below the `refreshToken` event handler that we created in a previous step:

```udiff
         return getMicroappToken(companyCode, spaceId, userToken, {...event.data.payload, appId: microapp.id});
       })

+      courier.on('showDetail', event => {
+        const microapp = microappsBySource.get(event.source)
+
+        const microappDetailIsNotRendered = appId => detailContainer.querySelector(`#${DETAIL_ID_PREFIX}${appId}`) == null
+
+        if (microappDetailIsNotRendered(microapp.id)) {
+          const detailFrame = h('iframe', {
+            id: `${DETAIL_ID_PREFIX}${microapp.id}`,
+            style: 'display: none;',
+            width: '100%',
+            height: '100%',
+            src: event.data.payload.url,
+            sandbox: buildSecurityOptions(microapp)
+          })
+
+          const existingDetail = detailContainer.querySelector('iframe')
+
+          if (existingDetail) {
+            const detailFrame = framesBySource.get(existingDetail.contentWindow)
+            courier.unregister(detailFrame)
+            detailContainer.replaceChildren()
+          }
+
+          detailContainer.append(detailFrame)
+
+          courier.register(detailFrame)
+
+          framesBySource.set(detailFrame.contentWindow, detailFrame)
+          microappsBySource.set(detailFrame.contentWindow, microapp)
+        }
+      })
```

In order for this to work we have to specify the `DETAIL_ID_PREFIX` constant. The code for this constant is below:

```js
      const DETAIL_ID_PREFIX = 'app-detail-'
```

Place this code below the closing bracket of the `renderMicroapp` method:

```udiff
       }

+      const DETAIL_ID_PREFIX = 'app-detail-'

       courier.on('ready', event => {
```

## Implementing the `hideDetail` Event

The code for the `hideDetail` event is shown below:

```js
      courier.on('hideDetail', event => {
        const frame = framesBySource.get(event.source)

        courier.unregister(frame)
        detailContainer.replaceChildren()
      })
```

This handler accomplishes two things. First, it unregisters the frame from our instance of `Courier` to clean up our event handlers. Second it removes the frame from the DOM so it is no longer visible to the user. Place this code below the `showDetail` event handler that we created in a previous step:

```udiff
       })

+      courier.on('hideDetail', event => {
+        const frame = framesBySource.get(event.source)
+
+        courier.unregister(frame)
+        detailContainer.replaceChildren()
+      })
```

## Adjusting the `ready` and `setSize` Event for Microapp Detail

Now we have to make an adjustment to the `ready` and `setSize` handlers due to how we have chosen to render the detail in this tutorial. First we have a new function to determine if the frame that we are processing an event for is a Microapp summary or detail:

```js
const isMicroappDetail = frame => frame.id.startsWith(DETAIL_ID_PREFIX)
```

Place this code above the `ready` event handler as shown below:

```udiff
       const DETAIL_ID_PREFIX = 'app-detail-'

+      const isMicroappDetail = frame => frame.id.startsWith(DETAIL_ID_PREFIX)
+
       courier.on('ready', event => {
```

We will now use this function to only set the `height` property of the `iframes` that are only for summaries using the code below:

```js
        if (!isMicroappDetail(frame)) {
          frame.style.height = `${event.data.payload.height}px`
        }
```

Place this code before the closing bracket of the `ready` and `setSize` handlers as shown below:

```udiff
       courier.on('ready', event => {
         const frame = framesBySource.get(event.source)

         frame.style.display = 'block';
+
+        if (!isMicroappDetail(frame)) {
+          frame.style.height = `${event.data.payload.height}px`
+        }
       })

       courier.on('setSize', event => {
         const frame = framesBySource.get(event.source)

-        frame.style.height = `${event.data.payload.height}px`
+        if (!isMicroappDetail(frame)) {
+          frame.style.height = `${event.data.payload.height}px`
+        }
       })
```

Please note that in the `setSize` handler we're replacing the existing `height` with the conditional version.

Now if you go over to your browser. Trigger the action to show the detail in your Microapp and it should display! It will produce a view that looks similar to this (although the number and types of microapps may be different for you):

[[assets/quick-start-microapp-renderer-detail.png|alt=Microapp Detail]]

Remember you may need to [refresh your OAuth 2 token](Quick-Start-Sending-and-Retrieving-Smart-Notifications#retrieving-a-workgrid-smart-notification) if your credentials have expired.

Congratulations! You have just built your first Microapp renderer.
