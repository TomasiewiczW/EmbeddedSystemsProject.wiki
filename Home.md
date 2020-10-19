Welcome to the EmbeddedSystemsProject wiki!
 Main goal of the project is to implement a system, which allows displaying IMU readings in Unity3D environment. To achieve this STM32 board is necessary, which communicates with IMU sensor via I2C interface, transform the readings to angular/quaternion positions and later sends it to the PC, which runs Unity3D simulation.
 Project milestones:
*   -> technical research - creating the schema of all hardware connectinos, finding the right algorithm for solving data from IMU, creating simple object in Unity3D;
*   -> interfaces - implementation of the connections between IMU-STM32, STM32-PC and PC-Unity3D;
*   -> developing data - reading data from IMU, solving data on STM32 by the algorithm, displaying angular change in Unity3D in real time;
*   -> fusion of the project - change of the reading of the IMU sensor is displayed in Unity3D environment in real time.
