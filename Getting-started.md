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

I then use these blocks to build my switch matrix. Every block is an **adress** in the matrix. Most switches just need 1 block. For instance, the brown block on Row 1, Column 5 represents the button used to set the bite point. Its adress is R1C5, or (1,5) in the code. _If you dive deeper into the algorithms, its adress in the matrix is actually [0][4], since the tables in the code starts with 0, and not 1. _Along with this adress, the sketch gives this button a whole bunch of variables connected to this adress; used for debouncing, determining how the switch works, duration of trigger pulses and much more. 

Some switches need two blocks (most encoders), and some up to 7 blocks (7-way/"funky" switch). 

**Each row and column in the matrix needs 1 digital pin from your microcontroller.** The example above has 7 rows and 7 columns, and uses a total of 14 pins. 

![image](https://user-images.githubusercontent.com/40788634/191214679-a6bf93db-3b8a-4dcb-85d8-b50004addcc5.png)

In this example, the project has a bit fewer switches, and can do fine with a smaller matrix. 5 rows and 6 columns for a total of 11 pins needed. 

## Matrix rules

In order to make the algorithms more memory- and processing friendly, they will make some assumptions regarding switch placement in the matrix. This means you have to follow some rules:
- Rotary encoders, 2-bit (2 blocks) or 4-bit (4 blocks) will require you to put all the switch blocks next to eachother on the same row. As in this example, 2-bit encoders marked in red. 

![image](https://user-images.githubusercontent.com/40788634/191216527-024504bc-e566-44d3-bea8-28d1dfe44cff.png)

The exemption being the rotary encoder on "funky" switches, which can be seperated, but still needs to be on the same row. Encoder blocks on row 2 are seperated, on row 5 next to eachother. Both are fine.

![image](https://user-images.githubusercontent.com/40788634/191217205-40ebc624-d074-4ecf-a8e6-daeaa2efaa36.png)

For 7-way switches, the position+push buttons (light blue and purple) all need to be on the same row, taking up 5 slots. They **don't** need to be next to eachother or in any order. The encoder (orange) can be placed on a different row. This means that if you include a 7-way switch into your project, you'll need at least 5 columns.

![image](https://user-images.githubusercontent.com/40788634/191218912-43284af8-672b-4cc9-aefe-2ec046dae25d.png)



