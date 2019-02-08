* https://learn.sparkfun.com/tutorials/experiment-guide-for-the-johnny-five-inventors-kit/experiment-12-using-an-lcd-screen* 

**Wav Trigger - Arduino tie-in **
http://blog.sparkfuneducation.com/use-sketchup-like-an-arcade-game-diy-hot-key-buttons
For the sound effects, we are using a WAV Trigger Board. This is one of the easiest ways to add sound to a project. Load up an SD card with audio files in WAV format. Name the files starting with "001", "002", "003"... to connect these audio files to the trigger pins on the board. When these pins are grounded, the respective file will play. The WAV Trigger Board can play up to 14 tracks simultaneously. It's a pretty neat board. When wiring this up, make sure that you have a common ground across all circuits. 
* https://github.com/SketchThis/SketchUpArcadeMachine/blob/master/SketchUpArcade.ino
* byte startUpWAVPin = 6;
* byte bombWAVPin = 7;
* //trigger start-up sound.
* digitalWrite(startUpWAVPin, LOW);
* delay(100);
* digitalWrite(startUpWAVPin, HIGH);

Supports up to 2048 uncompressed 16-bit stereo WAV files up to 44.1kHz – CD quality
Polyphonic! Play and mix up to 14 stereo tracks independently and simultaneously

