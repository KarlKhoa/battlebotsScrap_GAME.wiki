Movement
Acceleration is handled by Rigidbody.AddForce which allows for semi realistic movement, bots do not instantaneously move at max speed nor stop after moving at max speed, and can gain momentum
Turning has the same consideration using Rigidbody.AddTorque to turn the bot, giving it the same semi realistic movement properties as the acceleration