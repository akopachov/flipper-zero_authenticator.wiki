Assuming that you successfully [[got Flipper Authenticator application|How to get it?]] on your Flipper Zero device, what to do next?

First of all, connect your Flipper Zero device to [qFlipper](https://docs.flipperzero.one/qflipper) application to sync Flipper Zero clock and make sure they are precise. Remember, you have to do it from time to time, because Flipper Zero device has known clock-drifting problem.

Then, well, it may sound obvious, but START the APP! 😄 

Once you start application for the first time it will ask you whether you want to setup PIN or not:

![pin-question](https://user-images.githubusercontent.com/1217426/231974265-f03c1f01-d394-44ed-849f-5abb8e9043aa.png)

Regardless of your choice, all secret information will be encrypted, PIN is just adding one more factor to the encryption key. So just in case if you would like app to ask PIN every time you are opening Flipper Authentication - set it up, by picking "Yes", otherwise - do not set it up, by picking "No".

If you decide to setup pin, they you will be brought to the next screen, asking you to provide PIN sequence:

![setup-pin](https://user-images.githubusercontent.com/1217426/231978311-184759f6-2915-4dc8-939f-63e2f43da879.png)

Use directional pad on Flipper Zero device to enter PIN sequence, and then confirm your PIN by pressing "OK" (central) button on directional pad.

Regardless of whether you setup PIN or not, but finally you will be brought to "Token list" screen:

![token-list](https://user-images.githubusercontent.com/1217426/231979194-722cb948-0ee3-4304-a07f-eff73f081b13.png)

Initially this list is empty. But before we add first token, let's setup correct timezone offset. 

Because of Flipper Zero API doesn't provide an access to timezone offset it is necessary to set it manually for correct TOTP codes generation. You may find you timezone offset (or another name is "UTC offset") [here](https://www.timeanddate.com/time/map/), [here](https://www.utctime.net/time-zone-abbreviations), [here](https://time.is/) or on any other website found in [google](https://letmegooglethat.com/?q=What+is+my+timezone+offset).

Once you found your timezone offset, press "OK" (central) button on directional pad of your Flipper Zero device to get to Flipper Authenticator menu:

![menu](https://user-images.githubusercontent.com/1217426/231980811-6bb53858-b302-4c78-af79-043d5ad0e2c6.png)

Then use directional pad on your Flipper Zero device to navigate to "Settings" menu:

![settings-1](https://user-images.githubusercontent.com/1217426/231981689-e1cc3067-396f-468e-9369-358ff3ecbd88.png)

Once you come to "Settings" menu, use directional pad on your Flipper Zero device to set your timezone offset.

Once done, use "arrow down" key on directional pad to move to the end of "Settings" menu, until you see and select "Confirm" button.

![settings-2](https://user-images.githubusercontent.com/1217426/231982362-ab39f7c7-4321-41a1-85cb-0c45beb6c54c.png)

Press "OK" (central) button on directional pad of you Flipper Zero device, to confirm changes you made.

Once done, you will be redirected back to "Menu" screen. Press "Back" button on your Flipper Zero device to return back to "Token list" screen.

At this point you should be ready to add your first token to the app. Consider using [[this|How to add new token?]] guide to do that.