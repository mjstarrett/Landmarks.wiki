Video Tutorial (click to open or right-click and open in a new tab/window):
[![Alt Text Here](http://i3.ytimg.com/vi/i-8EgK6aoKs/maxresdefault.jpg)](https://www.youtube.com/watch?v=i-8EgK6aoKs&list=PLgdzQrR7Jr8U6y5Fl2MXlwxexYjHYJ-fu&index=4&t=0s "Getting Started With Landmarks: 03_DemoExperiment")

## Objective: Open and run the demo_SimpleSample_50x50.unity scene

1.  From the Unity Editor, use the Project window to open Assets/Landmarks/Scenes/demo/demo_SimpleSample_50x50.unity 
![](https://i.imgur.com/IOSEETW.png)

2.  *Optional* The experiment is set to operate on desktop interfaces by default. To use another interface (such as VR with the HTC Vive), use the hierarchy to navigate to the `LM_Experiment` GameObject (child of `_Landmarks_`) and select it. Click the dropdown next to "User Interface" in the inspector window and select the desired interface.
![](https://i.imgur.com/FvK2Kxn.png)

3.  Click the "Play" button in the Unity editor window and play the game. The experiment will include a welcome message, a target-learning phase (LearnTargets), navigation to each target in a random order, and an ending message. You have just completed a simple navigation experiment. 
![](https://i.imgur.com/KnE6xdg.png) 

4.  The data from sessions run in the Editor will be saved in the project folder somewhere within the data folder (e.g., './data/tmp/test.log') or the 'editor-data' folder (e.g., './editor-data/test.log') (note this file will be overwritten each time the scene is played from the editor window).
![](https://i.imgur.com/XuJFX0e.png)