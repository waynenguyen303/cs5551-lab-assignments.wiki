ASE Lab8 REST service Mashup

1. Create a Private REST service Mashup with Google Knowledge search, Yandex translator, and Pixabay images.
For this mashup, we will be working mostly with the back-end services of the stated API's. To implement this, Node.js express is used as our framework.  See MEAN stack.
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(46).png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(45).png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(44).png)
The above three pictures shows the json response when the API's URL is directly inserted into the address bar with its criteria.    




To integrate the mashup application, I first got the name and description from the Google API's Json response.  I then used those key words to get the Json response from the Yandex translator API.  Lastly I also used the name element as the keyword to get the Json response from the Pixabay API.  With all this, Node.js has a web service that we can combine all these responses into our own json format and apply to the web service(back-end).
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(43).png)  
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(42).png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(41).png)
The above 3 pictures shows the responses when the user submits a search in this application.



Lastly to put all this together, a simple HTML page is implemented where the user can enter a search and pick their language to translate to.  The results shown on the page comes from the back-end service i implemented as mentioned above.
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(39).png) 
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(38).png)
![](https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/blob/master/Documents/ASELab8%20Screenshots/Screenshot%20(40).png)



Why I chose these API's to integrate is because our main project is about learning a new language thru web/mobile applications.  This can be done thru on-line exercises or in our case a translated chat room.  Learning a new language can be very difficult and cultural/social differences can make this task even harder.  For example we can say soda, pop, cola, soft drink for the same item.  This is where the images can come in handy to re-assure the learner what they say is what they really meant.

Source Code:https://github.com/waynenguyen303/CS5551_WayneNguyen_Labassignments/tree/master/Sources/ASELab8