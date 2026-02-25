_[Back to Cagemaker PRCG (Parametric Rack Cage Generator) Wiki - Home](Home)_

---

_**Version and Revision History**_

 0.1 - 10 Aug 2025 
 * Initial Release
 
 0.11 - 29 Aug 2025
 * Added support for heat-set threaded inserts on faceplate ears for half- and third-width cages for 19" racks. (Requested by Github user "woolmonkey".)
 
 0.12 - 30 Aug 2025
* Added support for half-height cages as well as half-width for 10" racks. (Requested by Github user "FlyingT".)

 0.20 - 21 Dec 2025
   - Added the ability to split any cage in half, for printing within a smaller print volume, e.g., 10" 2U rack cage on a 220mm^2 print bed (e.g., Ender3). This requires additional compute time, however, as the script will create two complete copies of the full cage and then split them each in half so as to handle asymmetric cages.
   - Added an option for alignment pin holes on split cages, for better alignment and increased durability.
   - Added the capability to shift the cage side-to-side by changing an offset value.
   - Added the capability to modify the cage faceplate to add things like Keystone module receptacles and a few common cooling fan sizes.
   - Added an on-screen ruler to assist in determining offset values for shifting things around.
   - Added a configurable outline to indicate the build volume of the 3D printer to be used to print cages, for easier design planning.
   - Added better fastener support, including close-clearance, tapped, and heat- set inserts in multiple sizes (M3 to M6 and 4-40 to 1/4-20).
   - Added more verbiage to options in the Customizer to make the script easier to use.
   - Made bolt-together ears automatic for half-/third-width cages - selecting a partial-rack width auto-enables the appropriate ears on one or both sides.
   - Added the option to reinforce the faceplate by adding a "rolled edge" to the
     top and mottom edges on the back side of the faceplate.
   - Modified the support structure generation code to increase the structure's size when increasing the "heavy device" setting, which allows fitting smaller devices into fewer units when they don't require thickened supports. The new device height limit on otherwise-default settings is 28mm/unit.
   - Consolidated some options to make the script easier to use.
   - Fixed a number of bugs and consolidated the script's code.

 0.21 - 23 Dec 2025
 
   - Added a vertical offset setting, which adds the ability to shift the cage off vertical center.
   - Cleaned up code in a number of places (hat tip: Reddit user "oldesole1")
   - Fixed a number of new bugs.

 0.30 - 20 Jan 2026
 
   - Added an option to print the cage proper separately from the faceplate. On printers with a large enough bed to print a full-width faceplate, this dramatically reduces the amount of support required for printing, and decreases the filament cost by a good 20% or more. Print time is also considerably faster. Cage connects to faceplate with 1.75mm filament pins or M2 screws. A setting "snap_fit_tolerance" has been added to adjust the size of the sockets on the back of the faceplate to make for a better fit.
   - Added an option to make the bottom of the cage a shelf, which prints it as a solid side instead of removing most of it for ventillation.
   - Added an option to construct a multiple-device cage for housing more than
     one device of a given size, such as vertically-arranged Raspberry Pis,
     hard drives, etc. (Swap the device height and width parameters to house
     a device vertically.) Excellent for creating "sub-cage" style assemblies
     of same-sized devices. (Requested by Github user "AnthonyGress".)
   - Added an option to add a 1mm lip to the front of the cage to act as a
     retainer for the device in the cage. This also triggers recessing the
     device 1mm into the cage to compensate for the retention lip.
   - Converted number-based setting values to sliders to prevent several out-
     of-range errors.

0.40 - 22 Feb 2026
 
   - Added support for non-standard rack geometries, as well as alternative
     hole patterns for EIA-310 racks. This should allow the creation of usable
     rack cages for practically any rackmount system on Earth regardless of
     whether it complies with existing standards, as well as supporting any 
     newly emergent designs even if they don't match EIA-310 layout.
   - Added options for creating quarter-width cages for 19" racks. This allows
     for projects like placing four Raspberry Pis into a single unit of height
     on a 19" rack.
   - Added an option to round the corners of the faceplate cutout through which
     the device inserts into the cage. Note that this does NOT round the corners
     within the cage proper, so using either "extra support" or "make bottom a
     shelf" options might be advisable depending on the shape of the device.
     (Requested by MakerWorld user "eriekr".)
   - Added an option to create a faceplate without a cage, setting the height
     to a specific number of units. Modifications are still enabled, but most
     cage creation features become unavailable.
   - Added an option to only provide screw holes for the top-most and bottom-
     most mounting holes on the faceplate. This makes for neater aesthetics on
     small cages on small racks where there is no real need for a ton of screws.
   - Added options for placing mounting holes in ears along the shorter edge
     of a cage, or the corners of the cage opening, or both. Holes are aligned
     with the edge of the cage opening. This is intended to support subrack
     systems that insert into cage openings and secure with screws.
   - Added an option to make the sides of the cage solid instead of removing
     most of them for ventillation. (Requested by MakerWorld user "Stephen".)
   - Added an option to expend the gap between multiple devices, which can be
     useful for thermal management in densely populated builds. (Requested by
     MakerWorld user "Stephen".)
   - Added the capacity to change mounting hole sizes.
   - Expanded faceplate modifications to add support for 10mm, 12mm, 16mm, 
     and 19mm pushbuttons and panel lights, as well as dual 30mm and 40mm 
     cooling fans.
   - Adjusted spacing on split cages so that a 10" 2U cage can fit within a
     180mm sqare footprint - print a 10" 2U cage on an A1 Mini!
   - Added a "CAGE TOP" marker to the ruler feature, to make it more obvious
     which way is "up" relative to the faceplate.
   - Added a number of example printers to the list of sizes in the build outline
     option, to make selecting an outline size easier for several popular printers.
   - Added a unit-height indicator to the ruler feature, to make the size of
     the generated cage, in units, more apparent.
   - Revamped the layout of options in the Customizer, so as to more intelligently
     and sensibly group them.
   - Fixed a few edge-case bugs.
