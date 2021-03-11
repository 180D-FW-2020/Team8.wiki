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
`class MQTTLink` : subclass of PyQt's QWidget, manages the sending and acknowledgement of messages between users. Also stores and manages network information and can be polled for such by investigating the current state of the *`_MQTTLink__data_packet`* or *`_MQTTLINK__network_users`* member variables. Found in **mqtt_net.py**.

***

**Public Member functions:**

- `__init__(self,topic : str, user_id : str, color : list = [255,255,255], debug = True , parent=None)`: constructor setting up the link for a single user, takes the MQTT board to write to and the user's information.
- `send(message : dict = {})`: sends a message to the board of form specified by `msg_schema.json`. Details the final destination of the message
- `listen()` : starts the server listening to the board in a new thread. Will allow messages to be received in the format specified by `msg_schema.json`. This is implemented in the `__recieve__(message)` function.

**Signals**: 

- *`message`*: passes a filtered dictionary containing an array of messages in the form of `msg_schema.json` or a single one. This event allows interaction with any desired implementation of the server with a PyQt frontend.

**Additional features**: 

- Server uses stop and wait automatic repeat requests to ensure that the receiving user will get the intended message--even if they lose connection to the MQTT board or are currently offline. 
- maintains network information and can be polled for such
- retains number of messages sent
- optional debug state where print statements become active allowing the developer to have easy access to a multithreaded application and see the messages output by the server

## Gesture Detector
It should be noted that all forms of gesture detection feature integration with the `MQTTLink` object as to facilitate communication between a given controller and a given user. This will allow for the triggering of unique events on the client when the controller detects a gesture.

***

### Thresholding

The implementation for this is a little less object based--and more script oriented as the controller should be running a designated script. This lack of object oriented programming is changed in the SVM classifier as it is inherently a more complex implementation. The controller can be either run by itself by using the command: `python berryIMU.py`. This will run the script with inbuilt mqtt server with some default parameters. One can also choose to write a python file and include `import berryIMU`. The designated API is as follows:

- `runIMU(mqtt_test, reciever)`: this must be passed a MQTTLink object (defined above) and a designated receiver. Note, the receiver must match the name of another user for the link to connect to a specific user.

**Notes:**
This classifier supports three states--up, neutral, and down. These states have thresholds with the boundaries being +/- 60 degrees respectively. This is calculated using kalman filtering as provided by the berryIMU example code (tuning a separate kalman filter was not really a logical response). The functions built up will not send any information corresponding to the neutral state, but will send a single message in the format specified by `gest_schema.json` when a change of state occurs. The message will correspond to the most current state.

### SVM Classification

This section is broken into three different sections explaining the various moving parts to this classifier.
**Data Set Creation**: This is done using the `gest_database_create.py` script. This script can be modified to add different amounts of data to our dataset. Additionally, it is expandable to allow for classes to be added dynamically so they may be trained on for our classification--thus the classifier is easily expandable to allow for addition of an arbitrary number of gestures to the dataset. The key function call in this script is as follows:
- `IMUSampleObject: create_database(num_samples: int, database=None: Dataframe)`: This function takes in a number of samples that will be appended to each class the `IMUSampleObject` has been initialized to be aware of. Additionally, you can optionally pass in a pandas dataframe object if you wish to append the recorded data to a special database.

This script and class was used to create a database classifying between a left swipe and a nondescript set of movements denoted as "garbage". 1000 total recordings were made for us to train our data on.

**Training and Validation**: The aforementioned data was used to train a left swipe classifier. This was done using the `soft_SVM_trainer` object. This object is identical to our classifier, except that it actually implements the training capability and thus has the cvxpy dependency (that the raspberry pi cannot support due to a scipy conflict). This will optimize our linear classifier, and provide a method for classification. A breakdown of the functions used are shown below:

- `train(self, train_data, train_label, backdoor=False):` takes in data with its associated labels and trains the classifier to have a set of classifiers that will optimally classify the labeled data for an arbitrary number of classes specified on initialization. the backdoor option allows us to use previously made files to skip the training process (used in the live recording).

- `classify(self, test_data)` : this will take in test data and return a vector containing the results of the inner product with each of our classifiers and the test data. This gives us a metric upon which we can decide the most likely class in a one vs. one classification method.

- `f(self, test_results)` : takes the results of the classify function and performs a multiplication with our allocaiton matrix that determines the label of our classification. This is used to determine the final label in testing.

We trained our classifier on 800 data points and validated it on a set of 200 data points. We resulted in an 88.44% accuracy, which was satisfactory, and as a result we have saved the corresponding coefficients in a `*.csv` file in the data folder of our repo.

**Real Time Classification**: This is done using the IMUSampleObject. For our project we have initialized it with a sampling rate of 30Hz, and 50 samples per measurement. This object uses a sliding window with 50% overlap to classify actions. The process of sampling at the given rate, classification, and updating a server through MQTT on the gesture results is all handled in a single function: `run()`. In live testing this performs quite well, there is the occasional misclassifcation, but the object itself is quite responsive.

*Note: If you are having difficulty finding the IMU, there is an issue where newer versions of raspbian block access. This can be worked around by creating the file `/etc/udev/rules.d/99-i2c.rules` and adding the line `SUBSYSTEM=="i2c-dev", MODE="0666"` to the file. This will provide you with access if this situation applies to you.*

***

## Homography
Found in **src/imgproc/video_embedder/vid_embed_gui**. Generates a mask on a video feed image on top of the chosen model image and overlays video playback. Core homography functionality with PyQt integration outlined in `class VideoOverlayCarousel`, which was later adapted to be integrated with main PyQt GUI application.

`class VideoOverlayCarousel`: homography algorithm to generate a mask when detecting reference image within an OpenCV camera feed and overlay video playback. PyQt freezes the video playback to the initial frame, so the resulting implementation is closer to the image overlay used in the primary application. 
*  `model:np.array` : reference image path. Homography will look for this image within the OpenCV camera feed.
*  `overlay:dict` : dictionary containing videos in mp4 to be overlayed.
*  `counter:int` : controls which video capture will be overlayed

*  `run` {args: `videoimage:np.array`, `cameraimage:np.array`}: runs the video embedder that generates a mask overlay using homography. Makes function calls to private member functions `generateMatches` and `embed`, which finds keypoint matches between the model image `model:np.array` and camera image `cameraimage:np.array` and overlays a video frame `videoimage:np.array` on top of the camera feed, respectively. Handles the indexing logic for video carousel functionality and thresholding to generate accurate image overlay when appropriate.

## AR Chat
Found in **src/gui/archat**. Implements chatboard display on top of the homography-generated mask.

***

`class ARChat()`: generates UI display of multi-client chatboard. 
*  `topic:str` : the mqtt topic the board is following.
*  `messages:dict` : stores all string messages sent to the chatboard.
*  `rooms:dict` : stores string names of all chatrooms available to the user.
*  `roomIndex:int` : identifies which chatroom in the list of chatrooms is currently being displayed.
*  `wordlimit:int` : constant integer representing number of characters allowed each line.
*  `boardpath:str` : stores dir path where outputted image will be saved in.
*  `stagedMessage:str` : stores information of message that is queued by user to send.

*  `post` {args: `user:str`, `message:str`, `color:tup`, `time:dict`, `overflow:bool`}: posts a message to the currently-active chatboard. The message includes information about the user, their color, and time posted. Overflow is a default parameter that handles word overflow.
*  `stage` {args: `message:str`, `index:int`}: queues a message to the user's staging area. The queued message is placed in the user's message box below the chat log. Index is a default parameter that handles word overflow.
*  `getPath` {args: none}: returns the dir path where the outputted image will be saved.
*  `addRoom` {args: `topic:str`}: appends topic to `rooms:dict`.
