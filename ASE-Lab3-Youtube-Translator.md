ASE-Lab3 A web application with OAuth Login and a mashup of YouTube data to translate into different languages

Part 1. OAuth Login and Registration.

To complete this feature, I first made a simple wire-frame for the login page and the registration page.  A simple navigation bar is present on all the pages to tell users that they are logged in or not and links to other services. Angularjs is used or some controls and bootstrap for some styling notifications.

![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshotwireframe3.2.png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshotw.png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshotw.png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshot%20(34).png)
The above first 3 pictures are the wire-frames and the last above picture is the implementation of the login and registration pages in the web applicaiton.


Once the login and registration pages are made, we then need API/client-ID keys from a variety of sources to use their services. In our case, Google Apis are used for login and YouTube Data, Yandex for translation, and Facebook for login also.
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshot%20(35).png)
With these OAuth Apis implemented, Users can quickly login with their registered information from Google or Facebook.  Users can also register manually for this web application.  The user's information is then saved locally.  This is used for display in the navigation bar.
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshot%20(36).png)
The above pic on the left shows the users Facebook name and image, while on the right is Googles name and image in the navigation bar.

Part 2. YouTube search and Translation of the user's entered keyword.

Only when logged in, the web application goes into its home page.  Again a wire-frame and implementation of the page is first made with intuitive UI/UX.  
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshot%20(37).png)
On this page, users will enter keywords into the search bar.  There is no submit button since this application will return back data instantly.  The above picture shows the results of 'ball' in English and Japanese.  
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshot%20(40).png)
The above picture shows more results in different languages for the Keyword and any translatable words in the YouTube title and description. Also on the right, a drop down menu to pick the language is shown.

For this home page, I again used Google's Api to get the video information then used Yandex Api to translate any useful text and then displayed the information back to the user. Hopefully in an intuitive way.

Lastly, for the picture below the user can click the log-out button on the navigation bar or the Login link on the bottom of the home page to either log out or return back to the login page.
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASE%20Lab3%20Screenshots/Screenshot%20(41).png) 


Source code for ASE_Lab3: https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/tree/master/Sources/AdvSoft_Lab3
  


 