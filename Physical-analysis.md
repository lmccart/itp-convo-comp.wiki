## Technical
  * [Computer Vision for Artists and Designers](http://www.flong.com/texts/essays/essay_cvad/) by Golan Levin 
  * [Face Tracking Notes](https://github.com/kylemcdonald/AppropriatingNewTechnologies/wiki/Week-2) for Appropriating New Technologies / Face as Interface workshop, Kyle McDonald
  * [Eye Tracking Notes](https://github.com/kylemcdonald/AppropriatingNewTechnologies/wiki/Week-5) for Appropriating New Technologies, Kyle McDonald
  * [Computer Vision in Interactive Art](https://docs.google.com/document/d/1Yky5TpKrxNDQzD7sXQ8gGpYFTsQhac1PrjYLQ3X_zJQ/edit?usp=sharing), Kyle McDonald
  * [Computer Vision: Algorithms and Applications](http://szeliski.org/Book/) by Richard Szeliski
  * [OpenCV-Processing book](https://github.com/atduskgreg/opencv-processing-book/blob/master/book/toc.md) in progress by Greg Borenstein includes a great ontology of computer vision. He's also responsible for [Making Things See]
(https://github.com/atduskgreg/Making-Things-See-Examples) which focuses on Kinect.

## Tools

#### Processing
  * Face detection with OpenCV (opencv-processing)
    * [documentation](https://github.com/atduskgreg/opencv-processing)
    * [latest release](https://github.com/atduskgreg/opencv-processing/releases)
    * Examples
      * [detect face in image](https://github.com/shiffman/Faces/tree/master/OpenCV/SimpleFaceDetect)
      * [detect face in live video](https://github.com/shiffman/Faces/tree/master/OpenCV/LiveFaceDetect)
      * [scale down resolution for performance](https://github.com/shiffman/Faces/tree/master/OpenCV/LiveFaceDetect_scaled)
      * [save face as JPG](https://github.com/shiffman/Faces/tree/master/OpenCV/LiveFaceDetect_saveimages)
      * [track faces over time](https://github.com/shiffman/Faces/tree/master/OpenCV/FaceDetectMemory)
      * [save faces as images](https://github.com/shiffman/Faces/tree/master/OpenCV/SaveFaces)
  * Face recognition with [Rekognition](http://rekognition.com/)
    * [sign up for API key](http://rekognition.com/register/)
    * [Rekognition for Processing library](https://github.com/shiffman/RekognitionProcessing/releases/tag/0.1)
    * [HTTProcessing](https://www.dropbox.com/s/fqzddqqfhzt7580/HTTProcessing.zip) (also required)
    * Examples
      * [detect a face](https://github.com/shiffman/Faces/tree/master/FaceRekognition/FaceDetectExample)
      * [train a face](https://github.com/shiffman/Faces/tree/master/FaceRekognition/FaceTrainExample)
      * [recognize a face](https://github.com/shiffman/Faces/tree/master/FaceRekognition/FaceRecognizeExample)
      * [look at raw JSON](https://github.com/shiffman/Faces/tree/master/FaceRekognition/RawJSONExample)
      * [threaded request](https://github.com/shiffman/Faces/tree/master/FaceRekognition/FaceRecognizeExampleThread)
      * [putting it all together with live OpenCV](https://github.com/shiffman/Faces/tree/master/FaceRekognition/Greeter)  
  * [FaceTracker via OSC](https://github.com/shiffman/Face-It/blob/master/README.md#230-pm---face-tracking)

#### JavaScript
* Face detection with [jQuery.facedetection](https://github.com/jaysalvat/jquery.facedetection)
  * p5 examples
    * [detect face in image](https://github.com/lmccart/itp-convo-comp/blob/master/Computer_Vision/jquery.facedetection-p5/00_picture.html)
    * [detect face in video](https://github.com/lmccart/itp-convo-comp/blob/master/Computer_Vision/jquery.facedetection-p5/01_video.html)
    * [detect face in continuous video](https://github.com/lmccart/itp-convo-comp/blob/master/Computer_Vision/jquery.facedetection-p5/02_video_continuous.html)
* Face detection with [JSFeat](http://inspirit.github.io/jsfeat/sample_haar_face.html)
* Head tracking with [headtrackr.js](https://github.com/auduno/headtrackr) - [demo](http://auduno.github.io/headtrackr/examples/facetracking.html)
* Face tracking with [clmtrackr.js](https://github.com/auduno/clmtrackr)
  * p5 examples
    * [face tracking points](https://github.com/lmccart/itp-convo-comp/blob/master/Computer_Vision/03_clmtrackr-p5/00_face-tracking-capture.html)
    * [mouth tracking with sound](https://github.com/lmccart/itp-convo-comp/blob/master/Computer_Vision/03_clmtrackr-p5/01_face-tracking-audio.html)
    * [mouth/eye tracking with tts](https://github.com/lmccart/itp-convo-comp/blob/master/Computer_Vision/03_clmtrackr-p5/02_face-tracking-speech.html)
    * [emotion detection](https://github.com/lmccart/itp-convo-comp/blob/master/Computer_Vision/03_clmtrackr-p5/03_emotion.html)
* Eye tracking with [camgaze.js](http://aw204.host.cs.st-andrews.ac.uk/camgaze.js/)

#### openFrameworks / OSC

* [ofxFaceTracker](https://github.com/kylemcdonald/ofxFaceTracker) for direct use in OF.
  * [FaceOSC Downloads](https://github.com/kylemcdonald/ofxFaceTracker/downloads) for use with Processing and other applications
  * [FaceOSC + Syphon](https://github.com/downloads/kylemcdonald/ofxFaceTracker/FaceOSC-osx+Syphon.zip)
  * [Blink detection OSC](https://github.com/downloads/kylemcdonald/ofxFaceTracker/BlinkExample-osx.zip)
* [FaceShift](http://faceshift.com/)
   * [download free trial](http://www.faceshift.com/get-trial/) - 30 days only, noncommercial license avaialble for $150 and there may be a faceshift laptop in ER for checkout with academic license.
   * [ofxFaceShift](https://github.com/kylemcdonald/ofxFaceShift) for direct use in OF
   * [FaceShiftOSC tutorial](https://vimeo.com/46916078) from Kyle (note the tutorial uses an older version of FaceShift but concepts still apply).
   * [FaceShiftOSC download](https://github.com/kylemcdonald/ofxFaceShift/downloads)
* [FaceSubstitution](https://github.com/arturoc/FaceSubstitution) - [demo](https://vimeo.com/29348533)

## Survey
  * [Pay Per Laugh](https://www.youtube.com/watch?v=V0FowbxEe3w)
  * [Mark and Emily](http://keithlafuente.com/Mark-Emily), Keith LaFuente
  * [Eyewriter](http://www.eyewriter.org/)
  * [Could a virtual therapist really help with your personal problems?](http://io9.com/could-a-virtual-therapist-really-help-with-your-persona-508887569)
  * [Auto-Smiley](http://fffff.at/auto-smiley/), Theo Watson
  * [Sound Affects Performance](https://vimeo.com/33884207), Jack Kalish
  * [Face to Face](http://petapixel.com/2011/06/13/photographer-uses-mouth-as-a-camera/), Ann Hamilton
  * [Expression Dispatcher](http://www.di10.rca.ac.uk/gerardrallo/expressions-dispatcher.html), Gerard Rallo 
  * [Electric face stimulus](https://www.youtube.com/watch?v=pLAma-lrJRM), [expression transfer](https://www.youtube.com/watch?v=VtRVvBSbonk), Daito Manabe
  * [Squeeze Chair](http://wendyjacob.net/?page_id=123), Wendy Jacob
  * [Cheese](http://www.christian-moeller.com/display.php?project_id=36), Christian Moeller
  * [Happiness Hat](http://lauren-mccarthy.com/happinesshat/)
  * [The Augmented Hand Series](http://www.creativeapplications.net/openframeworks/the-augmented-hand-series/), Golan Levin, Chris Sugrue, Kyle McDonald
  * [Mother](http://www.inmilee.net/untitled.html), Inmi Lee and Kyle McDonald
  * [Standards and Double Standards](https://vimeo.com/33931469), Rafael Lozano-Hemmer
  * [Facial Weaponization Suite](www.zachblas.info/projects/facial-weaponization-suite/), Zach Blas
  * [Face Cages](www.zachblas.info/projects/face-cages/), Zach Blas
  * [CV Dazzle](http://cvdazzle.com), Adam Harvey
  * [Sharing Faces](http://www.creativeapplications.net/openframeworks/sharing-faces-seeing-yourself-reflected-in-the-image-of-others/), Kyle McDonald
  * [It's You](http://www.gravitytrap.com/artwork/its-you), Karolina Sobecka
  * [In Search of Personalized Time](http://i-s-o-p-t.com/), Taeyoon Choi and E. Roon Kang
  * [TypeFace](http://www.rhymeandreasoncreative.com/portfolio/index.php?project=typeface), Mary Huang

** Thanks Kyle McDonald and Dan Shiffman!