**1. Project objective:**
* The objective of this project is turning a Raspberry Pi into a client for Amazon's Alexa service, which allows the users to ask Raspberry Pi general knowledge question, such as the local time or weather.

***



**2. Components:**
* The assembled Raspberry Pi 
* Serial to USB cable
* Micro SD card
* External Speaker
* Microphone
* A button connected between GPIO 18 and GND

**Software & Download link**
* Putty :  http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html

***



**3. Setup Procedure**
* Register for an Amazon developer account. Create a free developer account at developer.amazon.com.
* Register your product and create a security profile.

 Allowed Origins: https://localhost:5000

 Allowed Return URLs: https://localhost:5000/code
* Clone the sample app:

  Use command: git clone https://github.com/sammachin/AlexaPi.git
* Update the install script with your credentials

  Paste the values for ProductID, ClientID, and ClientSecret that you got from your Security Profile
* Go to a browser type http://raspberry_ip:5000, then reboot the raspberry Pi
* After reboot, type the following commands

  cd AlexaPi/

  sudo python main.py
* Talk to Alexa and ask it simple questions.

***


**4. Summary:**
* The instructions will help the user correctly integrate Alexa's built-in voice function to Raspberry Pi. Once successfully setup the Alexa, the user can talk to the Raspberry Pi and ask it some simple questions.