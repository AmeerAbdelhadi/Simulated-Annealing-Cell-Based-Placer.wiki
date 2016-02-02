As in VPR*, with some scaling for the required cost function, the following parameter are used:

```
InitialTemperature	= 200  * InitialCost
FreezingTemperature = 5e-6 * InitialCost/NetsNumber
CoolingRate			= 0.95
MovesPerTemperature	= 10   * CellsNumber^(4/3)
```

* Alexander Marquardt, Vaughn Betz, and Jonathan Rose. 2000. Timing-driven placement for FPGAs. In Proceedings of the 2000 ACM/SIGDA eighth international symposium on Field programmable gate arrays (FPGA '00). NY, USA.
