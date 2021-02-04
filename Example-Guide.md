A walkthrough of the included example program and its capabilities can be found here. For documentation of the source code, see the [Technical Docs](https://github.com/180D-FW-2020/Team8/wiki/Technical-Documentation).

## MEAT-Chat
This example program creates an MQTT message board and overlays it onto a surface in the scene. The board can manage multiple publisher connections and features emote support.

The following list includes the names of each currently-available emote:
* !['grin'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/grinning-face_1f600.png) - 'grin'
* !['laugh'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/face-with-tears-of-joy_1f602.png) - 'laugh'
* !['smile'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/slightly-smiling-face_1f642.png) - 'smile'
* !['flipped'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/upside-down-face_1f643.png) - 'flipped'
* !['winking'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/winking-face_1f609.png) - 'winking'
* !['love'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/smiling-face-with-heart-eyes_1f60d.png) - 'love'
* !['silly'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/squinting-face-with-tongue_1f61d.png) - 'silly'
* !['thinking'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/thinking-face_1f914.png) - 'thinking'
* !['doubt'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/unamused-face_1f612.png) - 'doubt'
* !['whatever'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/face-with-rolling-eyes_1f644.png) - 'whatever'
* !['cringe'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/grimacing-face_1f62c.png) - 'cringe'
* !['frown'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/frowning-face_2639-fe0f.png) - 'frown'
* !['begging'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/pleading-face_1f97a.png) - 'begging'
* !['sad'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/crying-face_1f622.png) - 'sad'
* !['shock'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/face-screaming-in-fear_1f631.png) - 'shock'
* !['angry'](https://emojipedia-us.s3.dualstack.us-west-1.amazonaws.com/thumbs/120/apple/271/pouting-face_1f621.png) - 'angry'


### Setup
Enter the `src/gui` directory from your terminal and run the command `python app.py`. Make sure all dependencies have been installed and enabled beforehand.

You must have a working camera and microphone on your host machine in order to properly run this program. The better the microphone, the more likely the speech-to-text feature will correctly recognize phrases.

When you start the program, you will see a UI window appear: ![test](https://lh3.googleusercontent.com/jZHjypAk9m2joC2L6mlRvMDQjI29prKhQJ819z7pqHbytAmGSp6pfSIGS9HlYPmbO09qNffCnJHIW0p6UuKkdpgyubT6_i6M0MHkoHGEM-dsg3HExy51r-omF-7gEhBVrP4XVZ3Lq-sEKGo3Y9TblyM79onyHvrg-MLDdboqJFXKKvtoDDefwXFUIMl9A0mgFI7lm5a67WyioOlfltRm2V3xVb4MkiyzOmpM8hVx32x6Y3z3isTYbAlcokoOSNEx7mtBpJygz48bzwPKY-qxIYH3GABASVwK-04kTvzFR7zSo0TwMuFoy23wwsT_RmB7yJbAiXvMsQzspKLfqMYrZDoCjBRp1_knMDSTI_FXJJnTVwlTLVnnGZFQsBjJcP-sVLZ2vgQeGEqdnvJUFdaS2mPw3cwmPG2UJOmmxR4wEaHade-wFpy6zJOz84XMWqS6Ob-eq_68zGxjoMY0D2706QyixqHPqI5af-LnEXQQPcHrVQcOfMdL16acXybq9m4ozm70ddsDLwto0Rf6g9iQKqJDhhJ_9gy7zIDSEttPIZWx8eZcnnvJBVE50A7JOzAnFm8aIRIAQztulGYQZOro0DGsdyt_n5veJ5E2Jy8F_gv-ZAbV0B1hHr82FtaWhvr9IfgEi6UBiaim7Lh7rqsQSUi5HxFE5tDvWfzjiFBsPZHbDnAxpQ3JXPwXotVR=w660-h503-no?authuser=1)

### Usage

From this initial window, say **'start chatbox'** to pull up the chatbox window. The image overlay module will be looking for the image in `FILEPATH` within the camera frame. Display the image on a device or print out the image and hold it to the camera; the image overlay should place the chatbox window over it. 

From here, connections will be established to 3 separate MQTT servers. If you have an IMU connected, you can make a swipe gesture (horizontal translation + yaw rotation) to switch between the displayed message board. Emotes that are received will only be animated for the currently active board. 

You can start a speech-to-text message over MQTT by saying **'send message'**. The speech recognizer will listen for up to 5 seconds while you speak your message. After you finish saying your message (or after the timeout), you will be asked to confirm sending the transcribed phrase. You can say either **'yes'** or **'no'**. If you reject the message, you will be allowed to record another. If you accept, the message will be posted to the active board.

At any time during the message send process, you can say **'cancel'** to return back to the main window.

If you would like to send an emote, simply say **'slash emotename'** (replace emotename with the name of the desired emote -- see above) in your message and the MQTT manager will automatically recognize it. 

To close the chatbox, simply say **'close chatbox'**.