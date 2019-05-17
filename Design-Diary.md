### Process
First, I familiarized myself with the examples that came with the sensors. The Myoware code was very simple, reading the value, converting it into the voltage between 0 and 5 that corresponded to the reading, then printing the voltage to the serial monitor. I chose to use the original readings in my code, as there did not seem to be an added benefit to converting it. The pulse sensor came with multiple examples, and the main ones I investigated were the PulseSensor_BPM and Getting_BPM_to_Monitor. The first displays a constantly-updating graph showing the detected pulse readings (also the BPM and Interbeat Interval, but those were less interesting). I did not end up using this code, as it required the Serial Plotter and a baud rate of 115200, when I wanted to use the Serial Monitor and a baud rate of 9600. The other example code used both of those, and therefore I used that as a basis for my own pulse sensor code.

![Muscle sensor setup](https://user-images.githubusercontent.com/34217464/57952564-a3924380-78bb-11e9-8891-6e90f5cba4a1.jpg)

I initially attempted to have user input come as integers entered into the Serial Monitor, but I began running into the issue of it always detecting a serial input. I spent some time trying to troubleshoot this as well, but most of the advice I found was a variation of "let it read the input to nothing until it's done," which didn't work, as this issue was seemingly endless. I have included this code (ECE387final) so that my documentation is complete, but the serial input issues render it unusable.

![Pulse sensor setup](https://user-images.githubusercontent.com/34217464/57952402-1cdd6680-78bb-11e9-8a97-6ffded084881.jpg)

During this week, my laptop issues started affecting my Arduino board - my board now turns off randomly even when securely connected via the USB cable. As finals week went on, these outages became more frequent, until starting Thursday evening my board was off more than it was on. This was also the day that the serial input issues started interfering too much for that code to be productive, so I started a new file (ECE387finalTake2) and filmed demos in the times the board was working. However, since I was building and testing the new code piece-by-piece, the process was slow, and now at this point my board has not been on long enough to run any code for at least an hour. 

The current demo is not perfect, as the Arduino did not work for long enough time segments for me to troubleshoot why the average values always appeared as 0, and I missed some of the text that I was supposed to change from the heart rate sensor for the demo, but I have changed that in the code now.

### Obstacles
Some obstacles I encountered during this project:
* For some reason the getBeatsPerMinute() function only worked when I declared the variable in the same line as I called the function. This did not occur to me as a potential issue for a very long time, so I wasted a lot of time troubleshooting this.
* Serial input issue.
* Laptop issues turning off Arduino for longer and longer periods at a time with shorter and shorter working periods.
* Sometimes my board would have an hour or so where it would not upload the code. This may be related to my other laptop problems, as I never found a solution beyond waiting.