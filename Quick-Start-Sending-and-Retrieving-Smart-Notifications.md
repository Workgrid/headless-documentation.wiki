# Quick Start

Welcome to our quick start guide on sending and retrieving Workgrid Smart Notifications. This page will give you an introduction to two of our primary APIs to send and retrieve Smart Notifications in Workgrid.

# You will learn

* How to provision credentials for our client APIs
* How to provision Workgrid app credentials
* How to send a Workgrid Smart Notification
* How to retrieve a Workgrid Smart Notification

# Prerequisites

* You have access to a Workgrid tenant
* You are an _Organization Admin_ in your Workgrid tenant

# Provisioning Client Credentials

The first step is to open your web browser and navigate to `https://${companyCode}.workgrid.com/console` and sign in. After signing in to the Workgrid Console navigate to the "Toolbar" section by clicking on the item below:

[[https://github.com/workgrid/headless-documentation/blob/master/assets/toolbar-navigation-item.png|alt=Toolbar navigation item]]

Once in the Toolbar section click "Add Toolbar":

[[https://github.com/workgrid/headless-documentation/blob/master/assets/add-toolbar.png|alt=Add Toolbar]]

Then fill in the "Name", "Description" and click "Generate Credentials":

[[https://github.com/workgrid/headless-documentation/blob/master/assets/adding-a-toolbar.png|alt=Adding a Toolbar]]

Be sure to save the `clientId` and `clientSecret`. You will not be able to retrieve the password again.
