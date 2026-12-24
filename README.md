# Sendbird Chat & Calls Integration

This sample project integrates Sendbird's Chat and Calls SDK. 

## Configure your application

Create or select a test application with Chat and Calls enabled in the [Sendbird Dashboard](https://dashboard.sendbird.com). Replace `<#AppID#>` in [`AppDelegate.swift`](CallsChatSample/AppDelegate.swift) with the App ID in double quotes.

You don't need to change any security setting. Keep **Access token permission** on **Deny login** and **Allow retrieving user list** off, which are the defaults for new applications. The sample signs in with an access token and offers only its own two test users as chat partners.

### 1. Create two test users

Create `sample-alice` and `sample-bob` with an access token each, in one of these ways. An access token works like a password: keep it out of your code, Git, and chats.

**Sendbird Dashboard** — Select your application in the [Sendbird Dashboard](https://dashboard.sendbird.com), go to **Users**, and click **Create user+**. Enter the user ID and a nickname, select **Issue access token**, and click **Create**. Copy the access token of each user.

**Claude Code or Codex** — With the [Sendbird Client Plugin](https://tools.docs.sendbird.com/plugins/client) and the Sendbird CLI plugin installed, ask:

```text
In test app `YOUR_APP_ID`, create `sample-alice` and `sample-bob`. For existing users, ask before issuing new tokens. Save each access token to a separate private file outside this repository and tell me the paths. Keep tokens out of chat and Git. Leave the code and app settings unchanged.
```

**Sendbird CLI** — Use a verified Sendbird account and [Sendbird CLI](https://tools.docs.sendbird.com/readme/quickstart) 0.7.0 or later. CLI 0.7.0 requires Node.js 22.23.4+ (22.x) or 24.22.1+ (24.x).

```sh
npm install -g @sendbird/cli@latest
sendbird login
sendbird org list
sendbird app list
```

Replace `YOUR_ORG_ID` and `YOUR_APP_ID` with the IDs from the lists, and run both commands. Each one saves the new user, including the access token, to a new private file.

```sh
sendbird chat user create --org-id YOUR_ORG_ID --app-id YOUR_APP_ID --user-id sample-alice --nickname sample-alice --issue-access-token true --secret-output ~/sample-alice.json --yes
sendbird chat user create --org-id YOUR_ORG_ID --app-id YOUR_APP_ID --user-id sample-bob --nickname sample-bob --issue-access-token true --secret-output ~/sample-bob.json --yes
```

The token is the `access_token` value in each file. Delete the files when you finish testing.

### 2. Sign in

Sign in as `sample-alice` with its token on one simulator or device, and as `sample-bob` with its token on another. To start a channel, pick the other user. The sample stores the token on the device so that it can receive calls after a restart, and deletes it when you sign out.

To use other user IDs, change them in [`SampleUsers.swift`](CallsChatSample/SampleUsers.swift).

### In production

Your app gets the access token from your own server. The server checks who the user is and issues the token with the [Platform API](https://sendbird.com/docs/chat/platform-api/v3/user/creating-users/create-a-user). Never put a Platform API token in the app. Get the users that a user can chat with from your server, too.

### If something doesn't work

- **Sign-in fails**: Check that the access token belongs to that user ID and that both are from the application whose App ID you use. A user ID without a token can't sign in while **Access token permission** is **Deny login**.
- **The CLI can't save the token**: `--secret-output` writes only to a new file. Use a path that doesn't exist yet.
- **Creating a channel fails**: Create both test users first. The sample shows their IDs even if they aren't in your application yet.

## Requirements
- Sendbird UIKit SDK
- Sendbird Calls SDK
- Xcode 15 or later
- Swift 5 or later

For more information regarding Sendbird Calls and UIKit, please refer to these links below: 
- https://sendbird.com/docs/calls
- https://sendbird.com/docs/calls/sdk/v1/ios/getting-started/calls-integration-to-chat
- https://sendbird.com/docs/chat/uikit/v3/ios/overview
