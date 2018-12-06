During the development of Dashboard.net, I found a lot of utilities and procedures which helped with the development.

# Networktables server
Since Dashboard used networktables to communicate with the robot, I needed a way to simulate a robot connection. I found that by using the OutlineViwer jar file installed with the Eclipse installation of WPILib. 

What I would do is open the OutlineViewer while connected to the robot and then save the state using `File->Save State`. Then when I didn't have access to the robot, I would open the OutlineViewer in server mode (one of the options when you open it) and load the state using `File->Load State` and navigating to the saved state file.

Then I would open the command prompt and find my local IP address using `ipconfig`. Should be the number after `IPv4 Address`. 

Then in the dashboard I would set the networktables address to the IP address found in the command prompt.

This process allowed me to simulate real robot networktables structures and values all without having a real robot. 

Archive of [OutlineViewer.jar](https://drive.google.com/file/d/1z6oXfmWhXt7lLRBKAeNzPtyyeSkVqFRC/view?usp=sharing)