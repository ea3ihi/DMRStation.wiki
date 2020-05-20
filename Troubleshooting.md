# Display access

Depending on what user your pi runs by default you might have display access issue if you run the application from a terminal. Sometimes it is just a matter of setting the DISPLAY variable before starting the program.

`DISPLAY=:0 ./DMRstation`

# Audio issues

DMRStation uses Pulse Audio as sound backend, so again the user running the application must have access to the Pulse services and hardware.

One thing to test is running the command `pactl info` before running the application. If you get the list of cards you are probably good to go, but if you get a connection error instead, then something has to be fixed...

Try stopping and restarting the pulse server:

`pulseaudio -k`

`pulseaudio --start`

Take into account that you can have audio output via the HDMI link to your monitor by default.





