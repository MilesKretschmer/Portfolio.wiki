At the beginning of this week, I investigated the problems with the Slushengine GPIO pins. On
Monday, I identified that the problem was in fact the set GPIOState function’s inability to write to
port B. Leo and I had been working together on this problem, and he rewrote the function, which
we tested, and verified that it solved the problem.



 After this, I began working on writing a Kernel
Module to shutdown the Raspberry Pis when the move to reserve power. On the first day of this,
I worked on loading kernel headers, and testing that they worked, which took a fairly long time,
as it is substantially more complicated to do on the Raspberry Pis than on a desktop. The day
after that, I had a setback, when the memory for the Raspberry Pis was moved around, and the
one I had worked on got lost. That day, i reloaded and tested the kernel headers on new memory,
and set up a place to work so that this wouldn’t happen again. The following day, I began to write
kernel modules. I started with one that simply turned on an LED, so I could learn the requisite C
and the special formats required for kernel programming. Testing this module not only verified
what I learned about kernel programming, but also taught me a bit about the architecture of the
Raspberry Pi board, as I had to solve a few problems regarding the correct GPIO pin to use. The
other problem I needed to resolve was the make file not working, which I learned how to properly
use as well. After this module, I wrote a module that would register when a button was pressed,
using an interrupt. By doing this, I learned how to use interrupts in kernel space, and, on the
side, how to debounce an input. After writing and testing this module, I adapted it to shut down
the Raspberry Pi upon receiving a signal that it had switched to reserve power. By the beginning
of the next week, this still had the problem that I was unable to find a way to cleanly shut down
from Kernel space, but was otherwise functioning.