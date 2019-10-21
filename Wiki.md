# Introduction

This is intended to be a quick reference guide for using the WebSocket demo.

>*Currently, websocket responses can only be viewed in Chrome and the Firefox v71 (developer client).*

1. Open dev tools (F12).
2. Navigate to the 'Network' tab.
3. Look for 'echo.websockets.org'
4. Click on the 'Messages' tab.
5. Type your message in the text field.
6. Click the 'Send Message' button.

>**Note:** You may need to refresh your browser after opening the network tab.

If everything worked correctly, you should see a message sent to the server and then echoed back to you.

## Firefox Support

Currently, Chrome is the only browser with a public release that supports debugging WebSockets. However, Mozilla is in the process of developing a robust server messaging tab for Firefox. You can experiment with their new WebSockets system by downloading the [Firefox developer client](https://www.mozilla.org/en-US/firefox/developer/).

Checkout [this article](https://hacks.mozilla.org/2019/10/firefoxs-new-websocket-inspector/) if you'd like to learn more about the new features coming.

## Additional Comments

If you disconnect from the server, you'll have to reload your browser to reconnect. I intend to add a reconnect feature and more browser support in the future.