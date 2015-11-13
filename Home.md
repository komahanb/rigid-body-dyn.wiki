Welcome to the rigid-body-dyn wiki!

This code is aimed at simulating the kinetics and kinematics of rigid bodies in arbitrary translatory and rotational motion. Examples of such systems include satellites in orbit, linked pendulums and so on.

> The code is currently under development and is not suitable for applications.

*Features yet to be implemented:*

>> Implement a iterative solver and preconditioner (using PETSC)
>> Implement joint equations
>> Implement support for multiple-bodies
>> Handling the amount of data that is printed on to the console and files (e.g. PRINT_LEVEL=LOG,DEBUG,ALL)
>> Introducing error codes within the program for better exception handling (e.g. ERR = 500,501,502)

*Issues to be resolved:*

> Exact Jacobian seems to have issues with rotation and translation matrices 