In this week, Monday was part of a 3 day weekend, and I was out sick Tuesday, so I was only in
class 2 days. During these days, i primarily worked on soldering boards, and then began work on
fixing problems in the Slushengine and its extensions that control the robotic arms and perpetual
motion machines. In the soldering that I did during this week, the biggest challenge I faced was
coming up with a method of soldering pins into a board in a dense grid, where many were
immediately adjacent to each other, potentially causing problems. Came up with a method of
inserting the solder from above, and holding the iron parallel to the board, perpendicular to the
pins to apply heat, and spreading flux with the tip of a wire to ensure that connections were neat
despite the lack of precision in applying heat and solder. I originally began work on the Robotic
Arms and Perpetual Motion Machines by being asked to solder a connecter to supply power to
one of the boards. After this, I began working on solving the problems they had on the level of
control. I used a logic analyzer to determine which pins it was able to activate, in order to test the
boards that extended the output. In doing so, I found that the Slushengine was unable to activate
the port B GPIO pins, so I began looking through the code that the Raspberry Pis were running
to see if I could find a software explanation. On Friday, the libraries fore these devices were being
rewritten, and other problems, notably connection issues with the SPI seemed to be causing the
problems, so I worked on other things, mostly more soldering where it was necessary and fixing
miscellaneous wiring issues. On Monday of the next week, I found that in fact the SPI connection
was not the problem, although it did require extra steps to detect the relevant device, and rather
the Slushengine’s own library was unable to write to GPIO port B pins. After some looking
through this library, I found that the function it used to set the GPIO state was only equipped to
write to port A pins, and it had to be rewritten.