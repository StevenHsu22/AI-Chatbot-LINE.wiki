# Welcome to the AI-Chatbot-LINE Wiki!

## Table of Contents

1. [LINE Setup](#line-setup)
2. [ENV Setup](#env-setup)
3. [Usage](#usage)

## LINE Setup

**1. LINE Developers Setup**

Before you start developing a LINE chatbot, you'll need to set up a LINE Developer account and create a new Channel. Here are the detailed steps:

**1.1 Create a LINE Developer Account**

1. Go to the [LINE Developers](https://developers.line.biz/) official website.
2. Log in or sign up for a LINE account.
3. Complete the account setup and enter the Developer Console.

**1.2 Create a New LINE Channel**

1. Once logged in, click on the “**Console**” on the left sidebar to enter the console.
2. Click the “**Create a new provider**” button on the top-right corner.
   - A provider is your organization or team name. This will be the management unit for all your LINE Channels.
3. Create a new “**Messaging API**” Channel.
   - Choose “Messaging API” as the application type.
   - Fill in the basic information such as app name, description, etc.

**1.3 Configure Channel Basic Information**

1. **Channel ID**: After the setup is complete, a Channel ID will be generated. Make sure to keep this ID for future reference.
2. **Channel Secret**: This key will be used to connect your app with the LINE platform. Keep it secure.
3. **Channel Access Token**: This token will be used to communicate with the LINE API.

**2. Set Up LINE [Rich Menu](https://developers.line.biz/ja/docs/messaging-api/using-rich-menus/)** 

line_setting/upload_richmenu.py have a example to help you set up rich menu

## Usage


## ENV Setup

