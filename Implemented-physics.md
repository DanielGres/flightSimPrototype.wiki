The four forces acting on an aircraft are: 
```diff
+ Lift force
- Drag force
```
which are the most important for physics, and then there is gravity force in black and purple force as thrust.

![image](https://user-images.githubusercontent.com/110058074/220887623-dbc28495-06f8-47fb-9422-703afd0eaf63.png)

These are the four forces that act at aircraft during flight.
The gravity force can be put as a constant.
Thrust force is also easy to implement as its value is directly given by user.

Now for the drag and lift force a simple equation is used to determine their magnitude:

`
float liftForce = 0.5f * speed * speed * liftCoefficient * liftMul;
`

`
float dragForce = 0.5f * speed * speed * dragCoefficient * dragMul;
`

Where the coefficients are estimed by using "lift and drag curves" depending on angle at which the aircraft is rotated relative to its velocity.
For drag: 

![image](https://user-images.githubusercontent.com/110058074/220889262-9aec3638-1e16-47d7-a48c-9f4aadf7f705.png)

For lift:

![image](https://user-images.githubusercontent.com/110058074/220889328-8dba58a0-d2cc-4414-b6be-d2bc8f4c991a.png)

Each lifting surface such as wings, taileron, aileron, etc. has its own parameters and curves which are roughly similar to those above.
The result gives us forces acting on each part which looks something like this:

![image](https://user-images.githubusercontent.com/110058074/220889733-136320ec-4a15-48a2-a3ba-8c799e7da0fe.png)

Furthermore by changing ones part angle (ailerons, elevators and rudder) we can vary the lift force in the direction of rotation:

![image](https://user-images.githubusercontent.com/110058074/220890997-d5fd3176-573f-4d28-b648-c8eaaca5099c.png)

![image](https://user-images.githubusercontent.com/110058074/220891206-9a41ed83-ee0e-4bc1-b2c5-4cebf31c4967.png)

Which in result creates torque which steers the aircraft.
