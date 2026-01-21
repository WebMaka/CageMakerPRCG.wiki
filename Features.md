
<img width="71" height="55" src="https://github.com/user-attachments/assets/a944cb58-603e-4b6f-b607-0f58d7dc1779" />

_[Back to Cagemaker PRCG (Parametric Rack Cage Generator) Wiki - Home](Home)_

---

_**Features**_

### Create Widely-Compliant Rack Cages

* Generates rack faceplates that are designed to comply with EIA-310 standard mounting hole patterns, which is used on the vast majority of modern rack systems. Triple-hole, slotted, 1/2"-5/8"-5/8" staggered spacing, 1.75"/44.45mm "unit" height, sized for #10/M5 mounting hardware.
* Generates full width rack cages for 6", 7", 10", and 19" racks.
* Generates half-width, bolt-together cages for 10" and 19" racks. Mounting ears are automatically generated on one side of the cage for bolting two of them together.
* Generates one-third-width, bolt-together cages for 19" racks. Again, mounting ears are automatically added as required.
* Automatically adjusts height to fit the device to mount in full "unit" multiples by default, and half-unit multiples as an option.
* Full-unit cages are symmetrical by default. Half-unit cages are asymmetrical but two half-unit cages can be aligned by rotating one so its half-holes butt against its neighbor's half-holes.
* Half- and third-width cages can be mixed-and-matched for height - attach two 1U halves to a single 2U half.
* Automatically expands width to the full rack width to fit the device for half-width and third-width cages if a device is too large to fit in a partial-width cage.
* Enforces safe mounting by maintaining a minimum mounting clearance of 15.875mm or 5/8" on both sides of the faceplate.

### Durable Rack-Mounting For Smaller But Heavier Equipment

* Plus-profile corner-support structure for maximum stiffness with minimal area.
* Supports devices up to 5Kg or 11 lbs. per complete cage.
* Defaults to 4mm thickness for all flat surfaces, but this can be increased to 5mm or 6mm for greater stiffness and better support for heavier gear.
* Optionally add faceplate reinforcing to reduce twisting/cantilevering.
* Optionally generate additional supports on the top and bottom of the cage.

### Loads Of Customizable Cage Options

* The back, sides, top, and bottom of the cage proper are mostly open for ventilation as long as the device is at least 20mm deep on any given axis. (Back is always open with a retaining lip around the perimeter regardless of depth.)
* Easily create side-by-side cages for multiple same-sized devices - enter the dimensions of one device and increase the number of devices as needed. Excellent for mounting a lot of smaller things such as Raspberry Pis or external hard drives in minimal space.
* By default, a cage is centered both horizontally and vertically on its faceplate. Positioning can be adjusted on both axes to move a cage to the top or bottom, to either side, or a combination of both.
* Add up to two sets of add-on faceplate modifications, each of which can be one of the following:
  * A single Keystone receptacle
  * Two Keystone receptacles, either side-by-side or stacked vertically
  * Four Keystone receptacles in a two-by-two grid
  * Six Keystone receptacles in a three-wide-by-two-tall grid
  * A single 30mm, 40mm, 60mm, or 80mm cooling fan
* Faceplate modifications can be automatically centered between the device(s) and the edge of safe mounting area, or manually moved. Modifications are automatically centered vertically.
* Optionally make the "bottom" of the cage a solid shelf.
* Optionally add a 1mm retention "lip" on the front of the cage to help retain the device, which is recessed into the cage by 1mm to compensate.
* Selectable hardware for bolt-together and split cages - both metric (M3 through M6) and US-standard/imperial (4-40 through 1/4-20) hardware are supported, including both clearance and threaded hole diameters as well as common heat-set insert sizes by their thread pitch and mounting hole diameters.

### Wide Printer Support

* Adjustable clearance setting allows for "dialing in" dimensions to compensate for the dimensional accuracy of the printer.
* Can split a cage in half for printing on smaller-volume printers - print a 10" wide 2U tall cage within a 220mm print area. Split cages receive tabs and slots for attaching the halves together.
* Optionally add alignment pin holes to split cages - use small 1.75mm filament "pegs" to more accurately align the cage halves.
* Can separate the cage proper and faceplate into two components for faster printing on larger printers. Reduces print time by as much as 15% and reduces filament consumption by as much as 25%. (Separated cage should be attached to its faceplate with 1.75mm filament segments or M2 screws, and a suitable adhesive such as epoxy used to "weld" the two into a single unit.)

### Making Cage Design Easier

* Includes built-in "ruler" for easier layout. The ruler function automatically switches off when rendering a completed cage for printing.
* Automatically marks estimated print height for the Z-axis when the ruler is enabled.
* Optionally display an outline of the build volume of the printer, to help determine whether the resulting 3D object will fit the printer's working area.
* Intelligent problem detection warns of size/fitment issues and overlap, in order to make sure the cage will work as a real thing before spending the time and filament to print the cage. Modifications that cannot fit are automatically removed, and cages that are pushed too far to any one side are automatically recentered.
* Also runs in OpenSCAD Playground, a web-based port of OpenSCAD - design cages in a browser without having to install any software.
