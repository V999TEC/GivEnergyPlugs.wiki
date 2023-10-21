See also https://github.com/V999TEC/Octopussy/wiki/The-Home-of-Icarus  for background details to __Octopussy__

The GivEnergyPlugs project started as a way of exploring the GE API for the purpose of power monitoring using GE Smart Plugs

Having found the GivEnergy app less than satisfactory for monitoring my various GE Smart Plugs, it does have the functionality to switch a socket on or off, something that as yet I have been unable to do using the GE API.
I also didn't like the results I was seeing for power usage and wanted to see better granularity.

The project is pure java and the executable is a jar which runs unchanged on Windows or Linux providing a JRE is installed on those operating systems.

Have fun and take a look at the README at https://github.com/V999TEC/GivEnergyPlugs

The goal I am trying to achieve is to be able to record the power usage of a specific device (say a Bread Maker / Washing Machine / Dishwasher etc.) and store that pattern of usage in a log file that can be input to the __Octopussy__ project.
While the __Octopussy__ project can visually show the cheapest average import times for various fixed periods, it can do better by knowing the pattern of energy usage of a device.

## The Break Maker example

For example, a Bread Maker may take four or five hours to run it does not use the energy evenly.
There are times when it is using 500 watts but mostly it is resting, using very little power.
If we try to average out the power usage across four or five hours and look for the cheapest avergage price for a four or five hour window using __Octopussy__, it will indicate a specific window that is certainly better than a random choice.
However, if we input a log file of typical energy usage for the Bread Maker, __Octopussy__ can make an intelligent analytical suggestion of an optimum time to start the four or five hour task.
