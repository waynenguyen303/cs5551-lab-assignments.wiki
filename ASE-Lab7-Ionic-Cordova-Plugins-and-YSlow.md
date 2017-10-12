ASE Lab7

1. Integration of Cordova plugins using Ionic Framework


       A.  Extend ASE Lab6 and integrate Cordova plugin ==> PhotoViewer and PhotoLibrary plugins used.

![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/9b97531ed49dea891d57c563e5d8f86480fe3995/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(88).png)
The above picture shows ASE lab7 Ionic application running on a Chrome browser and an android emulator when the application is first launched. (See ASE Lab6 for initial Ionic application implementation)



![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(96).png)
The above picture shows on the left hand side an open plugins folder with all of the application relevant plugins.  For this app we will use the PhotoViewer and PhotoLibrary plugins. A list of Cordova plugins can be seen @ http://ngcordova.com/docs/plugins/.  


    B.  App UI and plugin usage

![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(89).png)
The above picture shows the results of the Google Knowledge Search ( 'cats' for the android emulator and 'Kansas City' for the chrome browser) when the user presses the submit button.  
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(90).png)
The user can then press on any of the Google search results(they are coded as buttons) and images from PixaBay will be shown on the right column of the page. (note that Pixabay may not have any images of Google results)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(91).png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(92).png)
The user then can press on the pictures and the PhotoViewer plugin will send the photo to the native viewer. ( Note this only works on the android platform and not the chrome browser.  Cordova plugins are made for mobile OS.) 
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(97).png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(98).png)
 Whenever the user presses the image icons, the photo is saved using the PhotoLibrary plugin.  Saved images can be viewed by pressing the "Go to Photo Album" button and then images can be swiped left or right to go to the next one.


2.  YSlow Performance rating of html.


        A. Add YSlow plugin to browser and run test.
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(93).png)
 ![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(94).png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE_Lab7%20ScreenShots/Screenshot%20(95).png)
Testing of this ionic application shows a grade of 78 points or "C".  This could be improved by not using a CDN or compressedd gzip files as seen on the first YSlow picture. Other useful information about the applications html can be inferred using YSlow(picture 2 and 3).  


Source Code: https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/tree/master/Sources/AdvsoftLab7

