# WIP

This article will provide you with all needed information and instructions to create an own module for the KP Liberation framework in accordance with our style and coding conventions.

## General Structure Overview
The general structure of a module has to be the following:
* XX_*moduleName*
    * folder `fnc`
	    * fn_*moduleName*_postInitModule.sqf
	    * fn_*moduleName*_preInitModule.sqf
	* folder `ui`
	* functions.hpp
	* globals.sqf
	* ui.hpp
	
with XX displays the load order number.
e.g. `03_respawn`

The preInitModule is optional and only needed if you really want to have something processed prior to the general mission initialization.