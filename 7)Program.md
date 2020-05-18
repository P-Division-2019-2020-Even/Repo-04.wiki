#include <Servo.h><br/>
int servo_d1=13,servo_d2=11,servo_U1=12,servo_U2=10;//assigning of pins to servos<br/>
Servo servoL1,servoL2,servoU1,servoU2;<br/>
int piezopin(7);<br/>
<br/>
int buttonstate1=0;<br/>
int buttonstate2=0;<br/>
void setup() {<br/>
servoL1.attach(servo_d1);//attaching servos to pins <br/>
servoL2.attach(servo_d2);<br/>
servoU1.attach(servo_U1);<br/>
servoU2.attach(servo_U2);<br/>
 pinMode(5,INPUT);<br/>
  pinMode(4,INPUT);<br/>
}<br/>
void function(int x,int f) // function for movement of sticks<br/>
{<br/>
<br/>
if(x==1)<br/>
{<br/>
delay(100);<br/>
servoU1.write(0);<br/>
tone(7,f,180);<br/>
for(int y=0;y<=50;y+=10)<br/>
{<br/>
servoU1.write(y);<br/>
delay(50);<br/>
}<br/>
}<br/>
else if(x==2)<br/>
{<br/>
delay(100);<br/>
servoU2.write(0);<br/>
tone(7,f,150);<br/>
for(int y=0;y<=50;y+=10)<br/>
{<br/>
servoU2.write(y);<br/>
delay(50);<br/>
}<br/>
}<br/>
}<br/>
void function2(int n,int angle,int del,int f)// function for movement of base<br/>
{<br/>
if(n==1)<br/>
{<br/>
delay(del);<br/>
servoL1.write(angle);<br/>
function(1,f);<br/>
}<br/>
else if(n==2)<br/>
{<br/>
delay(del); <br/>
servoL2.write(angle);<br/>
function(2,f);<br/>
}<br/>
}<br/>
void loop() <br/>
{<br/>
  buttonstate1=digitalRead(5);<br/>
  buttonstate2=digitalRead(4);<br/>
  if(buttonstate1==HIGH)<br/>
  {<br/>
function2(1,40,400,240); //function calling<br/>
function2(1,40,250,240);<br/>
function2(1,30,400,270);<br/>
function2(1,40,400,240); <br/>
function2(1,10,400,320); <br/>
function2(1,20,400,300);<br/>
function2(1,40,700,240); //function calling<br/>
function2(1,40,250,240);<br/>
function2(1,30,400,270);<br/>
function2(1,40,400,240); <br/>
function2(2,10,400,360);<br/>
function2(1,10,400,320);<br/>
function2(1,40,700,240);<br/>
function2(1,40,250,240);<br/>
function2(2,40,500,500);<br/>
function2(2,20,500,400);<br/>
function2(1,10,500,320);<br/>
function2(1,20,500,300);<br/>
function2(1,30,500,270);<br/>
function2(2,40,400,500);<br/>
function2(2,40,250,500);<br/>
function2(2,20,400,400);<br/>
function2(1,10,500,320);<br/>
function2(2,10,500,360);<br/>
function2(1,10,500,320);<br/>
  }<br/>
  if(buttonstate2==HIGH)<br/>
  {<br/>
function2(1,20,600,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,600,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,600,300);<br/>
function2(2,10,300,360);<br/>
function2(1,40,300,240);<br/>
function2(1,30,300,270);<br/>
function2(1,20,300,300);<br/>
function2(1,10,600,320);<br/>
function2(1,10,300,320);<br/>
function2(1,10,300,320);<br/>
function2(1,10,600,320);<br/>
function2(1,10,250,320);<br/>
function2(1,20,300,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,200,300);<br/>
function2(1,20,200,300);<br/>
function2(1,20,200,300);<br/>
function2(1,30,300,270);<br/>
function2(1,30,300,270);<br/>
function2(1,20,300,300);<br/>
function2(1,30,300,270);<br/>
function2(2,10,600,360);<br/>
function2(1,20,600,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,600,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,600,300);<br/>
function2(2,10,300,360);<br/>
function2(1,40,300,240);<br/>
function2(1,30,300,270);<br/>
function2(1,20,300,300);<br/>
function2(1,10,600,320);<br/>
function2(1,10,300,320);<br/>
function2(1,10,300,320);<br/>
function2(1,10,600,320);<br/>
function2(1,10,250,320);<br/>
function2(1,20,300,300);<br/>
function2(1,20,300,300);<br/>
function2(1,20,200,300);<br/>
function2(2,10,300,360);<br/>
function2(2,10,300,360);<br/>
function2(1,10,300,320);<br/>
function2(1,30,300,270);<br/>
function2(1,40,300,240);<br/>
<br/>

  }<br/>
<br/>

};<br/>

## APP FOR USER INPUT
![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%202020-05-01%20at%203.26.58%20PM.png)

![](https://github.com/P-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%202020-04-28%20at%205.03.08%20PM.png)