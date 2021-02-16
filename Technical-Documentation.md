An overview for the various modules of MEAT and their class references are provided here. For documentation on the included example program, see the [Example Guide](https://github.com/180D-FW-2020/Team8/wiki/Example-Guide).

Some member _`variables`_ and `methods` for each class are excluded; they are not intended to be called directly and thus are not presented here.

## Audio
Found in **src/envrd/audio**. Speech-to-text functionality is implemented in the `audio` module, in which microphone device handling, listening, and phrase recognition are defined.

***

`class SpeechRecognizer(keyphrases:dict)`: speech recognition and speech-to-text transcription. `keyphrases` dictionary must be of the form {str:boolean} for each key-value pair.
* _`phrases:dict`_: initialized to `keyphrases`.
* _`current_phrase:str`_: initialized to None.
* `listenForPhrases` {args: none}: continuously listens to a microphone source and transcribes speech sentence-by-sentence (using energy threshold to start/stop listening). If a sentence contains a phrase from _`phrases`_, the value of its respective key in _`phrases`_ is set to True. _`current_phrase`_ is set to the last-recognized sentence.
* `addKeyPhrase` {args: `keyphrase:str`}: adds `keyphrase` to _`phrases`_.
* `removeKeyPhrase` {args: `keyphrase:str`}: removes `keyphrase` from _`phrases`_.
* `resetCurrentPhrase` {args: none}: sets _`current_phrase`_ to None.
* `resetDetection` {args: `phrase:str`}: sets the value of `phrase` in _`phrases`_ to False, given that `phrase` exists as a key.


## GUI
Found in **src/gui**. All UI elements and display functionalities are present here. For image processing and computer vision classes, see **Image Processing**. All PyQt-based classes have "signals" and "slots"; these are part of PyQt's event-driven schema. More information [here](https://www.learnpyqt.com/tutorials/signals-slots-events/).

***

`class EmoteWidget`: subclass of PyQt's QWidget, spawns and manages emote pop-up animations. Found in **animations.py**.
* _`test:pyqtSignal(None)`_: connected to `create_animation`.
* `create_animation` {args: `imgname:str`}: spawns a new QLabel object which displays the image of `imgname` (based on images included in **data/resources.py**) at a random position and animates it with a random distance, direction, and motion pattern. The animation also fades the image in and out during the animation lifetime (set to 3000ms by default). Once the animation completes, the object is removed from the widget context and deleted.



## MQTT server

## Gesture Detector

## Hand Tracker
