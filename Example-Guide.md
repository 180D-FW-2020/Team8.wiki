A walkthrough of the included example program and its capabilities can be found here. For documentation of the source code, see the [Technical Docs](https://github.com/180D-FW-2020/Team8/wiki/Technical-Documentation).

## MEAT-Chat
This example program creates an MQTT message board and overlays it onto a surface in the scene. The board can manage multiple publisher connections and features emote support.


### Setup
Enter the `Team8/` directory from your terminal and run the command `python test/test_app.py`. Make sure all dependencies have been installed and enabled beforehand.

You must have a working camera and microphone on your host machine in order to properly run this program. The better the microphone, the more likely the speech-to-text feature will correctly recognize phrases.

You should also have a copy of `model_qr.png` (check the `data/gui` folder) in view of the camera - this QR code is the base on which the chatbox will be displayed. You can print the image on a piece of paper or display it on a smartphone or tablet screen; as long as the image is in frame, the chatbox can appear.

When you start the program, you will see a UI window appear, which should just include a live video feed streamed from your primary camera device. 

### Usage

From this initial window, say **'place'** to pull up the chatbox window. The image overlay module will be looking for the image in `model_qr.png` within the camera frame.

From here, connections will be established to 3 separate MQTT servers. If you have an IMU connected, you can make an "up" or "down" gesture to switch between the displayed message board. Emotes that are received will only be animated for the currently active board. 

You can start a speech-to-text message over MQTT by saying **'message'**. The speech recognizer will listen for up to 5 seconds while you speak your message. After you finish saying your message (or after the timeout), you will be asked to confirm sending the transcribed phrase. You can say either **'yes'** or **'no'**. If you reject the message, you will be allowed to record another. If you accept, the message will be posted to the active board.

At any time during the message send process, you can say **'cancel'** to return back to the main window.

If you would like to send an emote, simply say **'slash emotename'** (replace emotename with the name of the desired emote -- see below) in your message and the MQTT manager will automatically recognize it. 

To close the chatbox, simply say **'return'**.

There are also keybinds for these commands, should speech-to-text or IMU not work with your hardware.

P - place

R - return

M - message

C - cancel

Y - yes

N - no

S - gesture up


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

### Gesture Setup and running:
This section details steps intended to be taken on the raspberry pi. Begin by setting up your IMU with the device (further info given in technical docs). Once this is done and conda is installed run `./setup_rpi.sh` to setup all software dependencies--this may take a while. Run `conda activate meat` to activate the environment that you just created. The following steps can be followed to run the controller:

```
cd src/envrd/gesture_detector
python gesture_classifier_runner.py
```

This will run our pretrained model. The user can train their own model using the scripts provided and the steps outlined in the [Technical Documenation](https://github.com/180D-FW-2020/Team8/wiki/Technical-Documentation).

