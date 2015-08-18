UAL consists of commands, which look like random symbols. The most common commands look like ">" and "<" or "+" and "-". Each of these are doing something with the "cell byte."

# UAL Cells
UAL consists of 16 cells in a large table. A cell's byte can be any number at all, integer or float. Cells also have a boolean value called "Read Only." The name implies to what it does. In all actuality, cells can contain a great amount of data.

## Manipulating cells
UAL cells are manipulateable, meaning you can manipulate any spec of them at any time. As mentioned in the README.md, nothing is done through clicking or dragging, just typing. This is why UAL programs look like a long string of random symbols.

#### ">" Command
The ">" symbol allows us to proceed to editing the next cell. For example, if the current cell number was set to 1 (which is default), it would switch to 2, which is one right of the previous cell. Although, if you are trying to move right a cell whilst being on the 16th cell, most interpreters will bound back to 1.

#### "<" Command
The "<" symbol, much like the ">", moves one cell to the left. If you were on cell 2, you would be moved to 1. But if you are on 1 to start with and you attempt to move one left, most interpreters will bound to 16.

## Editing cell bytes
While a current cell is selected, you can edit the cell's bytes. Here are some of the most basic commands to be applied to a cell byte:

### Byte Editing Basics
#### "+" Command
The "+" command is very simple to understand. It simply adds the number 1 to the current cell's byte. If the byte was set to 0 (which is all cell's byte's default) it will be moved to 1.

#### "-" Command
The "-" command is the reverse operation to the "+" command acting similar except for adding -1 to the cell's byte.

#### "^" Command
The "^" command is as simple as multiplying the current's cell's byte by 2 and overwriting the byte with that, in other words duplicating the contents of the byte.