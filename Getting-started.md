### Matrix wiring

With the exception of analog inputs, all switches can be wired in a matrix. This is a technique often
used in keyboards, keypads and other devices with many buttons. The basic idea is wiring the buttons in
an array with rows and columns, and writing a code that “activates” each row at a time, checking all
columns on that row for connection before closing the row and moving on to the next. Effectively scanning
through the whole table of buttons. Instead of using 14 pins for 14 buttons, you can use 14 pins as a 7 x 7
matrix, allowing for 49 buttons. DDC can give a total of 128 button outputs.

## Planning the matrix

I used a spreadsheet to plan the matrix for my steering wheel:

![image](https://user-images.githubusercontent.com/40788634/191211323-10875150-163a-4f0e-8592-d08bd703719c.png)

Using colors for different kinds of switches gives me a good overview. The numbers in the blocks represent the actual joystick button number, more on that later. This is just an illustration of different blocks you can use to construct the matrix.

![image](https://user-images.githubusercontent.com/40788634/191212291-7e49c0ff-8039-435d-b81b-752512a5e36d.png)

I then use these blocks to build my switch matrix. Every block is an **adress** in the matrix. Most switches just need 1 block. For instance, the brown block on Row 1, Column 5 represents the button used to set the bite point. Its adress is R1C5, or [1][5] in the code. Along with this adress, the sketch gives this button a whole bunch of variables connected to this adress; used for debouncing, determining how the switch works, duration of trigger pulses and much more. 

Some switches need two blocks (most encoders), and some up to 7 blocks (7-way/"funky" switch). 

Every switch has its box, an **adress** in the matrix. 