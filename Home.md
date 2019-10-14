# Introduction

This is intended to be a quick reference guide for using the WebSocket demo.

**Note:** *Currently, only the Chrome dev tools are supported*

1. Open dev tools (F12).
2. Navigate to the 'Network' tab.
3. Look for 'echo.websockets.org'
4. Click on the 'Messages' tab.
5. Type your message in the text field.
6. Click the 'Send Message' button.

You should see the string sent to the server and then echoed back to you.

## Additional Comments

If you disconnect from the server, you'll have to reload your browser to reconnect. I intend to add a reconnect feature and more browser support in the future.