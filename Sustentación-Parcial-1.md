// David Rivera Cordoba 
// 000416335
// david.rivera@upb.edu.co

* int y 
* [RAM-16]-y
* int screen
* [RAM]-16384 - screen
* scanner Keyboard
* [RAM]=24576= Keyboard


***

* if(Keyboard=70){
* y=-1
* while(y<8192){
* y=y+1
* [RAM+1]=screen
* }

* }
* if(Keyboard=67){
* y=-1
* while(y<8192){
* y=y+1
* [RAM+1]=screen
* }

* }

* @24576 //teclado
* D=M
* @70 //tecla f = y = 70 | if(Keyboard=70)
* D=D-A
* @14 //pinta pantalla
* D;JEQ
* @24576 //teclado
* D=M
* @67 //tecla c = y = 67 | if(Keyboard=67)
* D=D-A
* @28 //limpia pantalla
* D;JEQ 
* @0
* 0;JMP
* @16 //y=[RAM=16]
* M=-1 //y=-1 while(y<8192){ 
* @16 //y=[RAM=16]|y=y+1
* M=M+1 //[RAM+1]=screen
* D=M
* @16384 //screen=[RAM]=16384
* A=D+A
* M=-1 //screen=-1
* @8192 
* D=D-A
* @16 //y=[RAM=16]
* D;JNE //}
* @0
* 0;JMP 
* @16 //y=[RAM=16]
* M=-1 //y=-1 while(y<8192){
* @16 //y = [RAM=16] | y=y+1
* M=M+1 //[RAM+1]=screen
* D=M
* @16384 //screen=[RAM]=16384
* A=D+A
* M=0
* @8192
* D=D-A
* @30
* D;JNE //}
* @0
* 0;JMP