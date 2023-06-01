The "layer0" folder contains the necessary code for generating the Block Error Rate (BLER) values. This code is responsible for calculating and evaluating the error rates in the simulation. The results obtained from this process will be saved in separate folders, each named according to the corresponding UE's coordinates. For example, if a UE has coordinates "ue_x(value)_y(value)", the results will be stored in a folder named "ue_x(value)_y(value)". 

To properly execute the simulation, the coordinates of the UE need to be provided as input to the main execution Python file named **"test.py"**. This file orchestrates the simulation and performs the necessary computations. In order to explore different positions of the UE along its designated path, you can utilize a bash script called **"run_test_shel.sh"**. This script automates the process of running the simulation with varying UE positions, allowing for convenient testing and analysis.

To ensure the bash script is executable, you can use the following command:  
    `chmod +x run_test_shel.sh`  

After making the script executable, you can run it using the following command:  
    `./run_test_shel.sh`  

This bash script serves as an illustrative example for creating the UE path and executing the simulation code.

If you need to modify the input parameters of the simulator, you can make use of the **"param.yaml"** file. This file provides a convenient way to adjust and fine-tune the inputs of the simulation according to the requirements specified in the accompanying paper. By modifying the parameters in the "param.yaml" file, you can customize the simulation settings and observe the effects of different input configurations.


