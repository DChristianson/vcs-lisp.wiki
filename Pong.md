This is an implementation of Pong in VCS Lisp.

![image](https://github.com/user-attachments/assets/f68e3b45-5fce-4263-9362-a99a2d26e725)

# Lambda Function

The Lambda function calls F with the argument 4. 4 represents the "left" direction on the keypad, which will send the ball to the left.

# F Function

This is the main game 'loop'. It consists of a sequence of commands:
* Move Player 0 using the G Function
* Move Player 1 using the G Function
* MOVE the Ball in the direction of argument a
* Call F with a new value of a:
  * IF there has been a collision, use the reflected direction
  * ELSE use the value of a

# G Function

This is the player control function. It consists of a single MOVE instruction that reads the current keypard/joystick direction.
