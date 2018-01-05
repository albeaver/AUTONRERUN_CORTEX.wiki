# Avoidable
## Non-simultaneous stop
 Sometimes, one side will stop before the other one does. It may look like:

`motor[port1] = 0;
motor[port2] = 0;
motor[port3] = 30;
motor[port4] = 30;
wait1Msec(30);
motor[port3] = 0;
motor[port4] = 0;
`
 In this case, I recommend that you have all motors stop at the same time. It has created greater accuracy in our tests. Example:

`
motor[port1] = 0;
motor[port2] = 0;
motor[port3] = 0;
motor[port4] = 0;
`