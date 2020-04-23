# Code to play Happy Birthday tune


![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%202020-04-23%20at%204.27.52%20PM.png)

![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%202020-04-23%20at%204.28.38%20PM.pngc)

![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%202020-04-23%20at%204.28.23%20PM.png)
#include <Servo.h>
int servo_d1=13,servo_d2=11,servo_U1=12,servo_U2=10;//assigning of pins to servos
Servo servoL1,servoL2,servoU1,servoU2;
void setup() {
servoL1.attach(servo_d1);//attaching servos to pins 
servoL2.attach(servo_d2);
servoU1.attach(servo_U1);
servoU2.attach(servo_U2);
}
void function(int x) // function for movement of sticks
{

if(x==1)
{
delay(100);
servoU1.write(0);
for(int y=0;y<=50;y+=10)
{
servoU1.write(y);
delay(50);
}
}
if(x==2)
{
delay(100);
servoU2.write(0);
for(int y=0;y<=50;y+=10)
{
servoU2.write(y);
delay(50);
}
}
}
void function2(int n,int angle,int del)// function for movement of base
{
if(n==1)
{
delay(del);
servoL1.write(angle);
function(1);
}
if(n==2)
{
delay(del); 
servoL2.write(angle);
function(2);
}
}
void loop() 
{
function2(1,40,400); //function calling
function2(1,40,250);
function2(1,30,400);
function2(1,40,400); 
function2(1,10,400); 
function2(1,20,400);
function2(1,40,700); //function calling
function2(1,40,250);
function2(1,30,400);
function2(1,40,400); 
function2(2,10,400);
function2(1,10,400);
function2(1,40,700);
function2(1,40,250);
function2(2,40,500);
function2(2,20,500);
function2(1,10,500);
function2(1,20,500);
function2(1,30,500);
function2(2,40,400);
function2(2,40,250);
function2(2,20,400);
function2(1,10,500);
function2(2,10,500);
function2(1,10,500);
};