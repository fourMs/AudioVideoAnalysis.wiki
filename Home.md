# Get started with AudioVideoAnalysis!

AudioVideoAnalysis is designed for realtime spectral analysis of video and audio. by clicking **record**, you record said information onto the applications Display Window. Alternatively, hit the `spacebar` to toggle recording on or off.


[[/figures/1-record.gif|record]]


## Device parameters

Before recording, make sure you have selected your desired device parameters. These include `camera device`, `camera format (resolution) and general audio settings` such as audio device, samplerate, buffersize, etc. The `refreshDevices` feature in the video section lets you refresh the video device list if you connect new video hardware to your computer while the application is running.   


[[/figures/2-device-parameters.jpg|devices]]


## Audio parameters

AudioVideoAnalysis features three distinct sections of audio parameters that affect the spectrogram printed in the Display window. These are `audio channels`, `color` and `processing`. 


[[/figures/3-audio-parameters.jpg|audio]]

The **audio channels** tabs decide which audio channels to use for our analysis. This can be handy if you have multiple active channels but you only want to analyze the spectral content of specific channels. In these cases, the **monitor** tab is quite useful. It enables you to monitor the incoming audio signal pre-recording.


The **logarithmic** dial controls how logarithmic we want our spectrogram frequency distribution to be. A *higher* logarithmic value will create a steeper logarithmic curve along the Y-axis of the spectrogram. 


[[/figures/4-logfreq.gif|logfreq]]


the **spectral blur** effect is, in principle, a vector-sized delay and can be used to create more generalized images of the audio amplitude and frequency content. The spectral blur has 3 modes: `no blur` - `blur` - `lots of blur`. 


[[/figures/5-spectral-blur.jpg|spectral]]



AudioVideoAnalysis also features **clickpoint data retrieval** of any recorded audio material. This means you can simply point and click anywhere in the display window and get the Amplitude of a certain Frequency(Hz) at a given Time(sec).



[[/figures/6-clickpoint.gif|clickpoint]]


**Note**: You can use the clickpoint feature, as well as manipulate the spectrograms color and logarithmic frequency distribution, post-recording.

## Video parameters

AudioVideoAnalysis also features three distinct sections of video parameters that affect the motion/videogram printed in the Display window. These are `image selector`, `color` and `filter`. There is also a preview window that lets you see how the video-feed is processed **before** it's printed on the main display window.


[[/figures/7-video-parameters.jpg|video]]


The **Image selector** lets you either view a videogram or motiongram in the display window. Both images express vertical motion over time, the only difference is that a motiongram has some additional pre-processing which further isolates motion and reduces image noise. 

When recording a motiongram, we can use a **binary** or "**regular**"(unary) noise reduction filter to reduce unwanted noise in our video-feed. The differences between these two filters are subtle, but a general tendency is that the **binary** filter is usually more "radical" than its **regular** counterpart. The preview window can help us see these effects more clearly.


[[/figures/8-mg-filters.gif|mg]]


**Note**: you can also manipulate the motion/videogram color post-recording.

## Display parameters

The application also features several display parameters that enable you to pre-configure and view your spectral recordings in various ways. The **Display** sections feature a `RefreshWindow` button that clears all content from the display window, as well as a `rate` and `grid size` function.


[[/figures/9-display-parameters.jpg|display]]


**Rate** controls how long it takes the spectral recordings to reach the end of the display window, or from x-min to x-max, effectively controlling the printing rate of the recording. Thus, a *higher* rate value will result in a *shorter* display length. This `Total Display Time` is dynamically expressed in seconds in the display section of the UI.  


[[/figures/10-rate.jpg|rate]]


There are also more display options in the **Menubar**.


[[/figures/11-menubar-display-options.jpg|displaymenu]]


The `Bring Display to Front` options will enable your display window to be glued to the front of your screen. Underneath, you will find 4 different **viewing options**. These toggle different ways to view your spectral recording in the display window.


[[/figures/12-view-options.gif|viewoption]]


Lastly, you can add **analysis markers** by toggling the `View Display Markers` and `View Display Grid` options. Furthermore, by configuring the `grid Size` you can change the size of your analysis grid. Beware that a grid size of 6 corresponds to a visible 4x4 grid. This is because it requires 6 vertical and horizontal lines to generate a 4x4 grid.


[[/figures/13-analysis-markers.gif|analysismarker]]


**Note**: You can resize the display window by simply clicking and dragging. Furthermore, you can change viewing options and add/remove analysis markers post-recording.

## Export your recordings

An important feature of AudioVideoAnalysis is the ability to export the images we create. Here, the applications post-recording processing abilities come in handy! By using these features we can find good images to export for further analysis.


[[/figures/14-export-options.jpg|expop]]


## Report a problem

Have you experienced errors or any strange behavior from AudioVideoAnalysis? If you take a moment and report it to us, you can greatly contribute to the development of this software. Clicking on _Help \> Report a problem\..._ opens your default internet browser and takes you straight to the Issues page at our Github repository for AudioVideoAnalysis. Here you can click on the (green) **New issue** button, and tell us about the problem.


[[/figures/15-report-issue.jpg|report]]