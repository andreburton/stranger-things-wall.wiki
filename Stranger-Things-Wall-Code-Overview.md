# Overview
This code is used to help implement a Stranger Things (season one) inspired alphabet wall.  The alphabet wall accepts and displays SMS text messages with help from a Raspberry Pi 3, electrical components, some Node JS packages, a set of addressable lights and some cloud-based services. There are other useful sites and projects that provide details on how to create an alphabet wall but I created this project to animate the alphabet wall to 1. meet my specific SMS and animation needs and 2. run on Node JS and a Raspberry Pi 3.  For more about the Stranger Things themed party the final alphabet wall was featured at, please visit https://andreburton8.tumblr.com/post/166952561582/stranger-things-themed-party.

![](https://78.media.tumblr.com/cb8a9d499c976b0b6089dc22d4cf7459/tumblr_inline_oyndp2Z6Yl1vpcotu_500.png)

Here’s a quick summary of the features of stranger_wall.js (if you’re looking to compare this with other alphabet wall code programs):

* The program listens to a Google Firebase instance for new text messages.  It will continually run, process and display new messages in real-time (from Firebase).
* When a new text message is received, it “flashes” the entire strand for a pre-defined interval (e.g. 5 seconds) to give the audience a heads up a new message is coming through - “hey all, pay attention to the wall!!”  This pre-configured value can be updated to fit your needs.
* For each letter of a message, the code provides a smooth transition between lighting each letter - i.e. it’s not an abrupt on/off between letters.
* You can turn on debugging and test the strand to wall positioning using node command line options.  This has proven helpful in troubleshooting and positioning the lights to the alphabet wall letters.
* The mapping of letters to positions on the strand (along with other values) are easily configurable through a separate JSON file.
* The program prints out each message received on the screen to the console.  This allowed you to quickly review messages displayed in case you missed a message (without going to the Firebase console).

The program is “blocking” and “sleeping” JavaScript code which generally breaks JavaScript best practices; these techniques were implemented to make sure the messages and associated letters displayed in the correct order and in a legible way to the wall’s audience.  Since the messaging display is single-threaded anyways (and I didn’t need Pi for any other purposes), I found this to be sufficient for what I needed.

Along with the Node JS program, the following software programs/services were setup and integrated to enable SMS text messaging.  All services are free as a trial.

* Twilio – this service that allows you to setup a new number and receive text messages.  Once you create your number and give it out to people before or during the party.
* Zapier – Zapier provides a number of “zaps” that allow you to use configurable integrations to pull and push data between software services.  I used it to create a zap to poll Twilio (once every 5 minutes) for new messages and route them to Firebase.
* Firebase – this real-time messaging and notifications cloud service from Google was used to store copies of text messages and pull them into Node JS.

If you want to use an Arduino Uno and are comfortable using C/C++, please consider following/using these very good and thorough instructions: https://www.hackster.io/rajington/stranger-things-lights-sign-costume-14132e?ref=user&ref_id=37227&offset=0.   Please refer to this link to setup Twilio, Zapier and Firebase if you proceed with running stranger_wall.js.  If you decide to forego text messaging, I think it makes sense to modify the Node JS code to periodically rotate through a pre-defined list of messages.

# Setting everything up
The dependencies are listed in package.json.  Here are the commands for installing the packages through npm:

    npm install firebase --save
    npm install firebase-admin --save
    npm install rpi-ws281x-native --save
    npm install sleep --save

You should be able to setup everything you need by updating the stranger_wall_config_pub.json file.

* letter_map: maps each letter to a position on the LED strand - e.g. Q is currently set to position 33.  Modify this mapping for your wall based on how your printed or drawn letters align to the strand.
* number_of_leds: modify this value based on the number of positions in your strand - e.g. 50 or 100.
* firebase_db_url: update this string to match your firebase URL.

Once you have the packages installed and config_pub file updated, run the following command from the command line to run the program:

    sudo node stranger_wall.js <debug or test>

If you specify debug, the program will include 'info' statements in the console log.  The test option simply iterates through the entire alphabet (A-Z) - useful in setting up your lights on the wall.  Not specifying an option will run the program normally.