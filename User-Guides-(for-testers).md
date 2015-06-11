Zalora Capture (ZC) provides a tool which helps testers record their test session, and reporting bugs from Chrome browser.


#### 1. Log in
After installing the extension, in your testing page, click on Zalora Capture icon in the browser navigation to get started. You'll see this popup.

![Popup](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_16-55-13.png)

Enter your JIRA username/password to log in.


#### 2. Start session
After logged in, click on "Start Session" to start your test session.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_16-56-37.png)

Note: 

* When you click on this button, the color of Zalora Capture icon changes to red (indicates that you are in test session).

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_16-57-44.png)

* When you hover on an element on the testing page, you'll see a yellow border around.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_16-58-26.png)

Do your works on your testing page.

#### 3. Report bug

When you have found a bug, click the Zalora Capture icon, then click "Report Bug" button on the popup.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_16-59-05.png)

You'll see Reporting Bug page. 

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_17-29-08.png)

On this page, you can:
* Using the drawing board, to highlight the part of the page where the bug lives, or what's wrong.
* Choose an issue type/ priority of issue you want to create, or the project contains your issue.
* Add more text to describe the problem.
* Attach more screenshots on your local computer.
* Include environment data, or javascript errors on the testing page. 

Click "Create" to fire the bug when you are ready.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_17-29-34.png)

A successful notice will be displayed.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_17-31-55.png)

Click on this notice to go to the created issue page.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_17-32-33.png)

#### 4. Repeat

Wayback into your testing page, and continue with your testing works. Repeating reporting bug process when you find a new bug.


#### 5. Stop session

Click on "Stop Session" button, when all your jobs are done.

![](https://github.com/zalora/zalora-capture/raw/master/docs/images/2015-06-05_17-30-01.png)

#### Note
- Recommendation: A session should contain the number of issues as small as possible. Because with last issues, there are a lot of session information step by step which might make developers confuse, and it's very hard to reproduce the issue. Previous steps maybe don't relate to the later issue.
- When the page changes URL, make sure that this page is loaded completely (until you see the yellow border again). So, the recorder can work properly.
- You can choose between reporting bugs directly or inside a session, it depend on your test cases. In many cases, if you report bugs inside a session (start with clicking on "Start session" button), we can have more useful information about what tester actually done to reproduce the issue.

#### FAQs

##### How recording works
The extension injects a content script in the tab under record which
- Adds event listeners to dom events including mousedown, mouseover, mouseout, change, submit, keydown, dbclick, and mouseup. All of the listeners are registered on document object in capturing phase, which guarantees we could intercept the events on most of the sites.
- When an event is caught, the content script will send info back to the background page including action, element locating related info,  iframe info etc.

##### What are recorded?
- The common actions while users are interacting with page, for example the clicks, types, selects, etc.
- The dom element's information which is used to locate it while playback.
- The data inputs like a query.

##### What are NOT recorded?
- The extension can only record Dom level events/elements, that said, anything outside the target page can not be recorded. For example, the browser back button, address bar etc.
- Flash can not be recorded.
- The keyboard strokes are not recorded, for example, "Enter" key. This excludes the typings in input boxes.
- Mouse wheel, right mouse click can not be recorded.
- Complex scenarios, for example, elements within dynamically created iframes can not be recorded.

##### Limitation

The extension currently only supports recording one Chrome tab at a time.

#### References:

- RPF https://sites.google.com/site/rpfwiki/about/basic-functionalities/new

