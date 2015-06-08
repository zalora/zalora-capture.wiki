Zalora Capture (ZC) provides a playback feature which helps developers reproduce the issue created by testers.


#### 1. Log in
After installing the extension, in your testing page, click on Zalora Capture icon in the browser navigation to get started. You'll see this popup.

![Popup](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_16-55-13.png)

Enter your JIRA username/password to log in.

#### 2. Playback
After logged in, click on "Playback" to start your test session.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_16-56-37.png)

A playback dialog will be displayed.

Select the issue in your project contains playback script. If it exists, there are several data about this issue:
- **Start URL**: The URL the tester started to test on.
- **User actions**: A chain of actions which tester does, to procedure the issue.
- **Screenshots**: Screenshot per recorded action.

Click on "Playback" button, to replay the tester's session:

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_17-31-00.png)

The extension will automatically:
- Opens a new tab and get content script injected.
- Parses the script and forms a list of commands. (for example: click..., type.. etc.)
- Sends a request to content script listener to execute command by command in the tab.
- Receives the result and either retries it or continues with the next command.
- Returns either a pass or failure when done.

##### The failures

Normally there are two types of common failures during playback.

- **URL redirection timeout**: This happens when an expected URL redirection takes too long (by default, greater than 40 secs). It could be caused by several reasons: 
  - The element you've interacted with doesn't go to the original URL anymore. 
  - The new URL takes too long until it finishes loading.

- **Dom element couldn't be located**: Since the fragility of web UI testing, once the dom elements are changed, it's possible that we couldn't locate the element anymore. Normally RPF retries to find the element for 6 secs by default until it reports the error.