# Overview
Using a Raspberry Pi, electrical components, some Node JavaScript, a set of addressable lights and some cloud-based services, I created a contraption that accepts and displays SMS text messages on a Stranger Things inspired alphabet wall.  There are other useful sites that provide details on how to create an alphabet wall but when reviewing options, there were differences between what was provided and what I envisioned.  There were also differences in the tech I wanted to use.  I already had a Pi and felt more comfortable with Node JS so most of my time was focused on getting Node JS running on Pi to speak to the strand.

This program (stranger_wall.js) listens to Firebase to pull in and display new text messages.  Here’s a quick summary of the features of my Node JS program and how it behaves (if you’re looking to compare this with other alphabet wall code programs):

* The Node JS program listens to a Google Firebase instance for new text messages.  It will continually run, process and display new messages in real-time (from Firebase).
* When a new text message is received, it “flashes” the entire strand for a pre-defined interval (e.g. 5 seconds) to give the audience a heads up a new message is coming through - “hey all, pay attention to the wall!!”  This pre-configured value can be updated to fit your needs.
* For each letter of a message, the code provides a smooth transition between lighting each letter - it’s not an abrupt on/off between letters.
* You can turn on debugging and test the strand to wall positioning using node command line options.  This has proven helpful in troubleshooting and positioning the lights to the alphabet wall letters.
* The mapping of letters to positions on the strand are easily configurable through a separate JSON file.
* The program prints out each message received on the screen to the console.  This allowed you to quickly review messages displayed in case you missed a message (without going to the Firebase console).

The code is “blocking” and “sleeping” JavaScript code which generally breaks JavaScript best practices; these techniques were implemented to make sure the messages and associated letters displayed in the correct order and in a legible way to the wall’s audience.  Since the messaging display is single-threaded anyways (and I didn’t need Pi for any other purposes), I found this to be sufficient for my project.

Along with the Node JS program, the following software programs/services were setup and integrated to enable SMS text messaging.  All services are free as a trial.

* Twilio – this service that allows you to setup a new number and receive text messages.  Once you create your number and give it out to people before or during the party.
* Zapier – Zapier provides a number of “zaps” that allow you to use configurable integrations to pull and push data between software services.  I used it to create a zap to poll Twilio (once every 5 minutes) for new messages and route them to Firebase.
* Firebase – this real-time messaging and notifications cloud service from Google was used to store copies of text messages and pull them into Node JS.

If you want to use an Arduino Uno and are comfortable using C/C++, please consider following/using these very good and thorough instructions: https://www.hackster.io/rajington/stranger-things-lights-sign-costume-14132e?ref=user&ref_id=37227&offset=0.   Please refer to this link to setup Twilio, Zapier and Firebase.  I do believe text messaging the alphabet wall is totally worth the effort.  People were totally blown away; I got a lot nerd street cred. If you decide to forego text messaging, I think it makes sense to modify the Node JS code to periodically rotate through a pre-defined list of messages.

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