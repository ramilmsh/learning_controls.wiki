# **What** is control?
In a general sense, a control system is a system that controls any other system. This definition, however, is not particularly useful to us, so for our purposes we will narrow it down a little bit:

> A **control system** is a piece of _logic_ that is designed to control a physical system (collection of actuators, motors).

The specific subset of control systems we will focus on, is software that uses approximation of physics of a system, in order to calculate a control vector. Control vector is simply a set of numbers that represent actions each of your moving parts should perform (for example, if you have 2 voltage-controlled motors (though you probably should use PWM, which we will talk about later), a control vector _[2.3, -4.5]_ will mean that motor1 should receive 2.3 volts, while motor2 receives -4.5 volts).

So, what does it mean to use approximation of a system's physics to control it? Let's talk about classic example of a reverse pendulum. [TODO: add image] Imagine you know length and weight of the rod, as well as the force exerted on its bottom. Question is, could you calculate what the pendulum's **state**, its position and angle to the surface, will be .01s later? -Of course! 

# **When** do you control?

# **Why** you should never create complex control systems, except when you do?

# **Why** do need to understand controls anyways?