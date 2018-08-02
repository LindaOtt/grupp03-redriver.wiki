## Manual testing
### May 30th, 20:40
**Description:** Rerun of manual test cases for F1-F4 and F13.   
**Tester:** Sofia Kristiansen  
**Version:** 0.3  

**Description of the test environment**  
MacBook Pro, macOS High Sierra version 10.13.4.  
Web browser:
* Firefox 60.0
* Chrome 66.0.3359.181
* Safari 11.1

Taurus PC, Windows 10.  
Web browser:
* Microsoft Edge 42.17134.1.0
* Firefox 60.0

iPhone 5s, iOS 11.4.  
Web browser:
* Safari 11
* Firefox 12
* Chrome 67

|Requirement|Test case|Status|Comments|
|-----------|---------|------|--------|
|F1 |T.1.1|Pass|**All devices:** Pass.|
|F1 |T.1.2|Pass|**All devices:** Pass.|
|F1 |T.1.3|Pass|**All devices:** Pass.|
|F1 |T.1.4|Pass|**All devices:** Pass.|
|F1 |T.1.5|Pass|**All devices:** Pass.|
|F2 |T.2.1|Pass|**All devices:** Pass.|
|F2 |T.2.2|Pass|**All devices:** Pass.|
|F2 |T.2.3|Pass|**All devices:** Pass.|
|F2 |T.2.4|Pass|**All devices:** Pass.|
|F2 |T.2.5|Pass|**All devices:** Pass.|
|F2 |T.2.6|Pass|**All devices:** Pass.|
|F3 |T.3.1|Pass|**All devices:** Pass.|
|F4 |T.4.1|Pass|**All devices:** Pass.|
|F4 |T.4.2|Pass|**All device:** Pass.|
|F4 |T.4.3|N/A|Not implemented. Not F4 in the product backlog anymore. New - F46.|
|F4 |T.4.4|N/A|Not implemented. Not F4 in the product backlog anymore. New - F46.|
|F4 |T.4.5|N/A|Not implemented. Not F4 in the product backlog anymore. New - F46.|
|F13 |T.13.1|Pass|**All devices:** Pass.|
|F13 |T.13.2|Pass|**All devices:** Pass.|
|F13 |T.13.3|Pass|**All devices:** Pass.|

**Points of improvement**  
1. **Solved** When trying to register with a faulty password, the error message is that the username is already registered. I checked the database, but a user with that username did not already exist. In other words the error handling doesn't work as expected, I was expecting the application to say that the password was faulty/too short. (Note: All other error messages works as expected)   

**Analysis**  
((Describe the feeling of the system, does it feel stable/shaky, what parts are good, what needs to be worked on.))

The system is self explanatory and feels stable. All of the tested parts are good and the only thing that needs to be worked on is further explained in the **Points of improvement** above.

The system feels stable on:  
* All of the tested devices and browsers.

***

## Manual testing
### May 31st, 08:57
**Description:** Rerun of manual test cases for F5-F7, F10 and F47.   
**Tester:** Sofia Kristiansen  
**Version:** 0.3  

**Description of the test environment**  
MacBook Pro, macOS High Sierra version 10.13.4.  
Web browser:
* Firefox 60.0
* Chrome 66.0.3359.181
* Safari 11.1

Taurus PC, Windows 10.  
Web browser:
* Microsoft Edge 42.17134.1.0
* Firefox 60.0.1

iPhone 5s, iOS 11.4.  
Web browser:
* Safari 11
* Firefox 12
* Chrome 67

|Requirement|Test case|Status|Comments|
|-----------|---------|------|--------|
|F5 |T.5.1|Pass|**All devices:** Pass.|
|F5 |T.5.2|Pass|**All devices:** Pass.|
|F5 |T.5.3|Pass|**All devices:** Pass.|
|F6 |T.6.1|Pass|**All devices:** Pass.|
|F6 |T.6.2|Pass|**All devices:** Pass.|
|F7 |T.7.1|Pass|**All devices:** Pass.|
|F10 |T.10.1|Pass/Fail|**Mac firefox, chrome, safari, iPhone safari, PC firefox, PC edge:** Pass.<br> **iPhone firefox, chrome:** Fail, unable to make a video call. Only a blank page is shown.|
|F10 |T.10.2|Pass/Fail|**Mac firefox, chrome, safari, iPhone safari, PC firefox, PC edge:** Pass.<br> **iPhone firefox, chrome:** Fail, receives call but is unable to answer it.|
|F10 |T.10.3|Pass|**All devices:** Pass.|
|F10 |T.10.4|Pass/Fail|**Mac firefox, chrome, safari, PC firefox, PC edge:** Pass.<br> **iPhone safari:** Pass/Fail, able to mute microphone, but in some cases the app freezes when trying to unmute. (See details below)<br> **iPhone firefox, chrome:** Fail, unable to test.|
|F10 |T.10.5|Pass/Fail|**Mac firefox, chrome, safari, iPhone safari, PC firefox, PC edge:** Pass.<br> **PC edge:** Pass/Fail, in some cases unable to hide the camera feed. (See details below)<br> **iPhone firefox, chrome:** Fail, unable to test.|
|F10 |T.10.6|Pass/Fail|**Mac firefox, chrome, safari, iPhone safari, PC firefox, PC edge:** Pass.<br> **iPhone firefox, chrome:** Fail, unable to test.|
|F47 |T.47.1|Pass|**All devices:** Pass.|
|F47 |T.47.2|Pass|**All devices:** Pass.|
|F47 |T.47.3|Pass|**All devices:** Pass.|
|F47 |T.47.4|Pass|**All devices:** Pass.|
|F47 |T.47.5|Pass|**All devices:** Pass.|

### Additional details from testing video calls
**Test case T.10.1**  
Unable to make calls from iPhone firefox and iPhone chrome regardless of which device and browser who was the callee.  

The table shows which device and browser that can call the specific callee.

|Caller|Callee|Comments|
|------|------|--------|
|Mac firefox, Mac chrome, Mac safari, iPhone safari|PC firefox|Pass|
|Mac firefox, Mac chrome, Mac safari, iPhone safari, PC firefox|PC edge|Pass, but takes a while to connect.|
|Mac chrome, Mac safari, iPhone safari, PC firefox, PC edge|Mac firefox|Pass|
|Mac firefox, Mac safari, iPhone safari, PC firefox, PC edge|Mac chrome|Pass|
|Mac firefox, Mac chrome, iPhone safari, PC firefox, PC edge|Mac safari|Pass|
|Mac firefox, Mac chrome, Mac safari, PC firefox, PC edge|iPhone safari|Pass|
|Mac firefox, Mac chrome, Mac safari, PC firefox, PC edge|iPhone chrome|Fail. Able to make call, but iPhone chrome can not answer it.|
|Mac firefox, Mac chrome, Mac safari, PC firefox, PC edge|iPhone firefox|Fail. Able to make call, but iPhone firefox can not answer it.|

**Test case T.10.2**  
Able to receive calls on all devices and browsers regardless of which device and browser who was the callee, but unable to answer the calls on iPhone firefox and chrome.

**Test case T.10.3**  
No problems whatsoever.

**Test case T.10.4**  
Unable to test on iPhone firefox and iPhone chrome, since it is not possible for these browsers to make or answer video calls.

On iPhone safari the application sometimes freezes when muting/unmuting the microphone. This happens when the caller is one of the following: Mac firefox, Mac chrome or Mac safari. Or the callee is one of the following: Mac chrome or Mac safari.

**Note!** The application does **not** freeze when the caller or callee is PC firefox or PC edge. Or when the callee is Mac firefox.

**Test case T.10.5**  
Unable to test on iPhone firefox and iPhone chrome, since it is not possible for these browsers to make or answer video calls.

On PC edge the camera feed can't be hidden by toggling the camera icon. This happens when the caller or callee is one of the following: Mac firefox, Mac chrome, Mac safari or PC firefox.

**Note!** One is able to toggle the camera feed on PC edge when the callee is iPhone safari. However, not when the caller is iPhone safari.

**Test case T.10.6**  
Unable to test on iPhone firefox and iPhone chrome, since it is not possible for these browsers to make or answer video calls.

***

### Points of improvement  
1. **Not solved** On Mac firefox: If the first thing I do is to start a solo-chat, I am not able to go into the chat page anymore. To start a chat room I have to go to the friends page and start a chat from there. Then I am able to go into the chat page once more.   
2. **Not solved** On Mac firefox: When leaving the only chat room created the user does not get redirected to the chat page. It loads forever.  
3. **Not solved** Unable to make video calls on iPhone firefox and iPhone chrome. Only a blank page is shown.  
4. **Not solved** Unable to answer video calls on iPhone firefox and iPhone chrome.  
5. **Not solved** On iPhone safari the application sometimes freezes when muting/unmuting the microphone. This happens when the caller is one of the following: Mac firefox, Mac chrome or Mac safari. Or the callee is one of the following: Mac chrome or Mac safari. **Note!** The application does **not** freeze when the caller or callee is PC firefox or PC edge. Or when the callee is Mac firefox.  
6. **Not solved** On iPhone safari there is no camera feed when calling PC edge.  
7. **Not solved** Unable to hide the camera feed on PC edge, except for when the callee is iPhone safari.  
8. **Not solved** Unable to make video calls from PC edge to PC firefox. The call ends by itself, but this might have to do that the call is made and received on the same PC.  
9. **Not solved** When PC edge, PC firefox or Mac firefox calls or gets called by Mac safari, and Mac safari hides the camera feed, the black box is shown in portrait mode instead of landscape mode.  

**Analysis**  
((Describe the feeling of the system, does it feel stable/shaky, what parts are good, what needs to be worked on.))

All of the tested parts are good, except for F10 video calls that the group has not been able to spend a lot of time on to get bug free. This is the main thing that needs to be worked on in the future to make the system feel stable. Suggestions as to what needs to be worked on is further explained in the **Points of improvement** above, and further detailed in the **Additional details from testing video calls**.

The system feels stable on:  
* Mac firefox, chrome and safari.  
* PC firefox and edge.  
* iPhone safari.

The system feels shaky on:  
* iPhone firefox and chrome, but this only have to do with the video calls not working properly in these browsers on iPhone. All other parts of the system feels stable on iPhone firefox and chrome.

***

## Automated testing
### Server stress test, May 31st, 14:40
**Test author:** Andrew Galbraith  
**Test runner:** Sofia Kristiansen  
**Description:** Stress testing the server with 200 users. Requirement P1.  

![jMeter table result May 31st](https://github.com/jimmybengtsson/grupp03-redriver/blob/master/documentation/img/wiki/jMeterTableResult.png)

![jMeter graph result May 31st](https://github.com/jimmybengtsson/grupp03-redriver/blob/master/documentation/img/wiki/jMeterGraphResult.png)

![jMeter summary report May 31st](https://github.com/jimmybengtsson/grupp03-redriver/blob/master/documentation/img/wiki/jMeterSummaryReport.png)