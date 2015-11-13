Welcome to the rigid-body-dyn wiki!

This code is aimed at simulating the kinetics and kinematics of rigid bodies in arbitrary translatory and rotational motion. Examples of such systems include satellites in orbit, linked pendulums and so on.

> The code is currently under development and is not suitable for applications.

*Features yet to be implemented:*

1. Implement a iterative solver and preconditioner (using PETSC)
1. Make the system under study unsteady. 
2. Implement joint equations
3. Implement support for multiple-bodies
4. Handling the amount of data that is printed on to the console and files (e.g. PRINT_LEVEL=LOG,DEBUG,ALL)
5. Introducing error codes within the program for better exception handling (e.g. ERR = 500,501,502)

*Issues to be resolved:*

1. Exact Jacobian seems to have issues with rotation and translation matrices (issue opened)
2. Energy imbalance
3. Study the steady-state convergence behaviour