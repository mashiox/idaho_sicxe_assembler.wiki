## START directive

```c++
bool is_start( string opcode )
```

returns true of opecode is 'START', false otherwise.

```c++
void handle_start( int start_address, string label )
```
* Saves (label, start_address) to symtab
* Set location counter (LOCCTR) to start_address.
* write to intermediate file

TODO: 
* Auxiliary function for hex string -> int
* Auxiliary function to write to intermediate file.

## END directive

```c++
bool is_end( string opcode )
```
Returns true if opcode is 'END', false otherwise

```c++
void handle_end( string label )
void handle_end( )
```
* Write final line to intermediate file
* Set program length as LOCCTR.

## WORD directive

```c++
bool is_word( string opcode )
```
return true if opcode is 'WORD', false otherwise

```c++
void handle_word( int constant, string label )
```
* Save (label, constant) to symtab.
* Increment LOCCTR by 3.

## RESW directive

```c++
bool is_resw( string opcode )
```
return true if opcode is 'RESW', false otherwise.

```c++
void handle_resw( int constant, string label )
```
* Create int array of size 3*constant.
* Save (label, array) to symtab.
* Increment LOCCTR by 3*constant.

**NOTE**
Unsure if making an array is the correct thing to add to the symtab (type map). The symtab may only take integer constants.
May be worthwhile investigating if choosing integer pointers is the correct choice for the symtab.

## RESB directive

```c++
bool is_resb( string opcode )
```
return true if opcode is 'RESB', false otherwise.

```c++
void handle_resb( int constant, string label )
```
* Create int array of size constant.
* Save (label, array) to symtab.
* Increment LOCCTR by constant.

## BYTE directive

```c++
bool is_byte( string opcode )
```
return true if opcode is 'BYTE', false otherwise.

```c++
void handle_byte( string byte_code, string label )
```

**TODO**
* Write auxiliary function for hex case. ie: x'h_1 h_2...' Ensure length is even.
* Write auxiliary function for char case. 
* Either function returns (int_code, byte_length) as a struct.

***

* Save (label, int_code) to symtab.
* Increment LOCCTR by byte_length.