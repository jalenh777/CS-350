# CS-350

Summarize the project and what problem it was solving.

This project focused on building a working smart thermostat prototype that could read room temperature, respond to button input, display system information, and simulate sending data to a server. The goal was to show how hardware and software work together in an embedded system instead of just writing code that runs on a screen. By combining the temperature sensor, LEDs, buttons, and display with a state machine, the system could monitor the environment and react based on user input and programmed logic.

What did you do particularly well?

One thing I think I did well was getting all the hardware pieces to work together consistently. Wiring the buttons, LEDs, and temperature sensor and then getting the GPIO interrupts to respond the way they should took a lot of trial and error. I also feel good about how the state machine turned out. Once everything was working, switching between OFF, HEAT, and COOL felt smooth and predictable, which made the thermostat behave the way it was supposed to.

Where could you improve?

If I could improve anything, I would spend more time planning the wiring and documenting connections before building. A few of my issues came from small wiring mistakes that took longer than they should have to track down. I would also add better debug messages or logging so if something stops responding, it’s easier to see what went wrong.

What tools and/or resources are you adding to your support network?

This project pushed me to rely on new tools and resources. I used GPIO documentation and resources given in the supporting materials area to understand why certain components were not responding. I also leaned on testing scripts to verify that buttons and LEDs worked before integrating them into the full system. These resources will continue to be helpful whenever I work with hardware interfaces or embedded systems.

What skills from this project will be particularly transferable to other projects and/or course work?

The skills from this project that can carry over directly to other work are things like reading sensor data, handling button interrupts, and organizing behavior with a state machine which are core ideas in embedded systems. I also learned how different it is to debug hardware and software together compared to debugging code alone.

How did you make this project maintainable, readable, and adaptable?

To keep the project readable and maintainable, I broke the code into clear functions and used the state machine to control behavior instead of putting everything in one place. That made it easier to follow what the system was doing and adjust logic without breaking other parts. I think this allows it to be adaptable since it being clear makes it easier to modify and adjust to where it needs to be. 
