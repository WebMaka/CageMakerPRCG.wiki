_[Back to CageMaker PRCG (Parametric Rack Cage Generator) Wiki - Home](Home)_

---

_**Configuration Options**_

CageMaker PRCG has a veritable boatload of options for generating useful rack cages. This page explains each of them in detail, and where possible/useful, includes pictures to show the results of enabling or tweaking them.

CageMaker PRCG includes a number of safeguards to make it harder to accidentally create a cage that cannot fit into a rack that reasonably follows the EIA-310 standard for 19" racks, which are also very popular dimensional requirements for 6" and 7" micro-racks as well as 10" mini-racks. If setting an option would result in a cage that "breaks" fitment rules, the script will display a warning in the render preview and send text detailing the issue into the console.  
<img width="471" height="576" src="https://github.com/user-attachments/assets/e73ff78e-dceb-48ce-9aad-1184787a5953" />

:new: Starting with version 0.40, CageMaker PRCG can optionally generate cages that do not follow EIA-310 by choosing the rack systems' geometry (namely, its "unit" height and mounting hole spacing) in the [**rack geometry**](#rack_geometry) option. In such cases, CageMaker PRCG will still enforce certain fitment rules:

* 5/8" or 15.875mm is reserved on either side for mounting.
* "Unit" size is changed to suit the non-standard setting, and will still automatically scale to suit the device dimensions.
* Cage positioning is still limited to fit within the selected width of the rack.
* Faceplate modifications are still prevented from overlapping the cage proper or the mounting space mentioned above.

&nbsp;

The typical dimensional, fitment, and sizing rules this script follows are summed up here:
<img width="960" height="408" src="https://github.com/user-attachments/assets/f6e1ab54-6d89-4496-96df-bff2017f73a4" />  
Dimensions for 6"/7" racks follow those for 10", with the obvious reduction of overall outer width.

&nbsp;

> [!IMPORTANT]
> The order that options appear in the Customizer (and by extension, in OpenSCAD Playground) has been changed in version 0.40. 

&nbsp;

## Important Notes On Viewing Angles

By default, CageMaker PRCG designs cages to be printed faceplate-down, and this orientation means that the default viewing angle
in OpenSCAD (and by extension, OpenSCAD Playground) will be as though looking at the cage from behind and above its "top" side. Starting with version 0.40, when the [**show ruler**](#show_ruler) option is enabled, a marker to indicate which edge is "top" will be shown to make it easier to determine "up" and "down" as cages are both vertically and horizontally symmetrical by default and only become asymmetrical by enabling or modifying some options.

&nbsp;

## Individual Options

### Target Device Dimensions

These settings determine the size of the cage CageMaker PRCG creates based on the dimensions of the device to be caged.

> [!TIP]
> Consult the manufacturer's information for the device in order to obtain its dimensions without having to measure them. Also, CageMaker PRCG does not support fractions of a millimeter in device dimensions - for measurements that are partial-millimeter, round up to the next whole number.

<a id="device_depth" />**device depth**  
Depth (front-to-back) of the device, in mm.

<a id="device_width" />**device width**  
Width (left-to-right) of the device, in mm.

<a id="device_height" />**device height**  
Height (top-to-bottom) of the device, in mm. This should EXclude any plastic or rubber feet on the bottom of the device, which should be removed.

> [!IMPORTANT] 
> Please be aware that CageMaker PRCG will automatically adjust final cage sizes to accommodate the size of the device to be caged plus the support structure that forms the cage proper. Height is automatically scaled by rack "units," where each "unit" of height is 1.75" or 44.45mm by default when [**rack geometry**](#rack_geometry) is set to any of the EIA-310 options. (Enabling the [**allow half heights**](#allow_half_heights) option will change the height scaling to instead be multiples of 7/8" or 22.225mm for EIA-310 racks, and half of the unit height for non-EIA.) Width is also adjusted where necessary, and especially so for half-, third-, and quarter-width cages - if a device is too wide to fit in a third-cage the script will try half-width then full-width, and if a device is too wide to fit into a half-width cage the script will switch to full-width. Really wide devices will be pushed over to the 19" size.

> [!TIP]
> For caging multiple smaller devices side-by-side with a [**number of devices**](#number_of_devices) setting of two or more, such as tiny-form-factor SBCs like a Raspberry Pi, swap the [**device height**](#device_height) and [**device width**](#device_width) setting values so that the devices are rotated 90 degrees, effectively standing them upright on their sides.

> [!TIP]
> If the device is not rectangular with squared corners, it may be useful to set options such as [**faceplate rounded corners**](#faceplate_rounded_corners), [**extra support**](#extra_support), and [**make bottom a shelf**](#make_bottom_a_shelf) to more safely support the device.

<a id="number_of_devices" />**number of devices**  
This setting creates multiple copies of the cage using the given device dimensions, stacked side-by-side and separated by a wall whose thickness is set by the [**heavy device**](#heavy_device) setting. This is useful for situations where a cage is needed to hold more than one of the same device, such as a cluster of Raspberry Pis or other SBCs.  
<img width="358" height="310" src="https://github.com/user-attachments/assets/5fd5318f-6db5-4009-81fc-ebaa086c64d5" />

> [!TIP]
> For caging multiple smaller devices side-by-side with a [**number of devices**](#number_of_devices) setting of two or more, such as tiny-form-factor SBCs like a Raspberry Pi, swap the [**device height**](#device_height) and [**device width**](#device_width) setting values so that the devices are rotated 90 degrees, effectively standing them upright on their sides.

<a id="multiple_device_gap" />**multiple device gap**  
:new: *NEW in version 0.40*  
Generate additional gap space between multiple devices. By default, multiple devices are separated by a wall whose thickness is set by the [**heavy device**](#heavy_device) setting, and this setting adds to that distance.  
<img width="646" height="227" src="https://github.com/user-attachments/assets/e1dc8d62-2c78-41d3-a297-aa7d6c56891c" />

> [!WARNING]
> This can dramatically increase cage complexity, which in turn substantially increases both print time and filament consumption.

&nbsp;

### Rulers/Guides

CageMaker PRCG provides rulers and guides for easier design.

<a id="show_ruler" />**show ruler**  
This setting will enable or disable the display of a measured ruler (graduated in millimeters) that will help in determining offsets for the cage proper, which by default is both vertically and horizontally centered within the rack space but can be moved to either side without changing its internal dimensions. This ruler is only visible when previewing the rack cage - it is automatically removed when viewing a split cage or rendering the cage to create a 3D-printable object.  
<img width="695" height="306" src="https://github.com/user-attachments/assets/14de19d6-3e03-459a-98ee-8f5bee9ce94a" />

<a id="show_build_outline" />**show build outline**  
Related to the [**show ruler**](#show_ruler) setting above, this setting will enable a cubic outline of the size of the given volume in millimeters. This serves as a guide for the 3D printer's build area, and is displayed when the ruler is enabled and subsequently is automatically disabled when rendering the cage, but unlike the ruler it is still displayed when the [**split cage into two halves**](#split_cage_into_two_halves) option is enabled. Setting this to zero disables the build outline regardless of whether the ruler is enabled.  
<img width="619" height="296" src="https://github.com/user-attachments/assets/4e02e242-ff00-40c7-95d7-351c980f19a2" />

> [!IMPORTANT]
> The outline assumes a truly cubic build volume and not a rectangular cuboid with differing axis lengths. Many printers have non-cubic build areas, with a Z axis that may be taller or shorter than the size of the "footprint" of the build plate. Plan accordingly when designing cages so that the cage's printed height does not exceed the printer's Z-axis print capability - to assist in managing this, the Z-axis height required for printing the cage is shown when [**show ruler**](#show_ruler) is enabled.

&nbsp;

### 3D Printer Support

Special settings for supporting larger or smaller 3D printers.

<a id="split_cage_into_two_halves" />**split cage into two halves**  
This setting instructs CageMaker PRCG to split the completed cage into two pieces and add tabs and corresponding slots to enable bolting the pieces together. Note that the split will happen at the center of the cage proper, even if its offset value has been changed and the cage is off-center relative to the faceplate, and if the [**extra support**](#extra_support) option is enabled the split will also be along the center of those extra support structures. This allows printing cages on 3D printers with smaller build volumes - a 2U tall, 150mm deep, full-width cage for a 10" rack can be printed within a build volume of 180mm^3.  
<img width="625" height="300" src="https://github.com/user-attachments/assets/4312ec76-6f31-4924-b0d3-f778097efe29" />  
This option pairs very well with **add alignment pin holes** as well as **extra support**.

> [!IMPORTANT]
> Enabling this option overrides the [**print cage separately**](#print_cage_separately) setting.

> [!NOTE]
> This is a tab-fits-into-slot style arrangement, and while the tabs are slightly undersized so as to fit into the corresponding slots, some modifications such as sanding may be required.

> [!TIP]
> Make sure to change the [**tap or heat set holes**](#tap_or_heat_set_holes) setting to select the fasteners to use to bolt these together. If a tapped or heat-set hole size is selected, it will be used for the holes in the slots into which the tabs fit, but the holes in the tabs will be whatever the close-fit clearance size is for the selected fastener's thread size. For example, if "M5 tapped (4.4mm hole)" is selected, the slot holes will be that size and the corresponding tab holes will automatically be set to "M5 clearance (5.25mm hole)". Selecting a clearance hole size will use that hole size for both tabs and slots.

<a id="print_cage_separately" />**print cage separately**  
This setting will trigger the separation of the cage proper from the faceplate, with the cage being flipped upside-down and placed next to the faceplate. This substantially reduces print time and filament consumption (by around 15% and 25%, respectively, for the default cage settings) but requires a large print volume and makes an overall weaker cage that has to be assembled prior to use. The two parts can be assembled with adhesive but should be held together at least initially with 1.75mm filament segments as pins or (better) M2 screws - holes are generated in both parts for this purpose.  
<img width="369" height="311" src="https://github.com/user-attachments/assets/39e5c68f-e3e2-40bf-8d4e-9d43668f7665" />

> [!IMPORTANT]
> This is designed for larger printers, as the cage generator cannot divide the print further to fit smaller print volumes without ruining its structural integrity.

> [!IMPORTANT]
> Enabling [**split cage into two halves**](#split_cage_into_two_halves) overrides this setting.

> [!TIP]
> The [**snap fit tolerance**](#snap_fit_tolerance) setting adjusts the sizing of the sockets on the back of the faceplate into which the cage's legs will attach. This should be a snug fit but not so tight that assembly is difficult.

&nbsp;

### Rack Settings

These settings tell CageMaker PRCG about the rack it should generate cages to fit, when possible.

<a id="rack_geometry" />**rack geometry**  
:new: *NEW in version 0.40*  
By default, CageMaker PRCG will create rack cages that comply with the EIA-310-D standard. This is the established standard used for 19" racks and has become the *de facto* "standard" for 10" mini-racks. This setting selects modifications to the standard, or as an alternative, ignoring the standard entirely for cases where a rack system has geometries that don't follow it.  
<img width="778" height="283" src="https://github.com/user-attachments/assets/4c0ab9e8-a6ca-467e-b23b-87f3dd1498ee" />

> [!TIP]
> When building cages for non-compliant rack systems, select the "unit" height and mounting hole spacing that matches those of the rack system. Note that non-compliant cages will not fit on EIA-310 compliant racks, so this option should only be used if it's absolutely necessary.

<a id="top_and_bottom_holes_only" />**top and bottom holes only**  
:new: *NEW in version 0.40*  
By default, CageMaker PRCG will create mounting hardware holes (slotted for #10/M5 screws) for every screw hole location regardless of height, which is likely overkill for small lightweight devices. Enabling this setting instructs CageMaker PRCG to only create holes for the top-most and bottom-most hole locations.  
<img width="376" height="314" src="https://github.com/user-attachments/assets/2db482db-d6b1-4fff-99d6-70677b855f70" />

> [!IMPORTANT]
> Please note that this option also affects the generation of holes on bolt-together ears for partial-width cages.
> 
> Do not use this option with partial-width cages when mixing heights, e.g., bolting two 1U halves to a single 2U half, as this option will also remove the needed bolt holes from the bolt-together ears.

> [!NOTE]
> When the [**allow half heights**](#allow_half_heights) option is enabled and the generated cage is a multiple of half units tall, the bottom-most hole will be the topmost hole closest to the top edge of the half-unit at the bottom of the cage. This is intentional as it prevents creating screw holes in weird places that may not align with screw holes or cage nuts on the rack's rails.

<a id="rack_cage_width" />**rack cage width**  
This determines the target size of the rack into which the cage is to be mounted. 6", 7", 10", and 19" will generate cages whose faceplates will cover the full rack width, 4.75" is a quarter-width cage for 19" racks, 5" is a half-width cage for 10" racks, 6.33" is a third-width cage for 19" racks, and 9.5" is a half-width cage for 19" racks.  
<img width="942" height="307" src="https://github.com/user-attachments/assets/30e599c2-2214-42df-8c04-e141a8aec3f7" />

> [!IMPORTANT]
> CageMaker PRCG will automatically scale this setting to accommodate a device that is too large to fit within the selected size, and will display a warning message in the console if this is the case. Be aware that the support structure to hold the device will add 16-20mm to its dimensions depending on the current [**heavy device**](#heavy_device) setting, so a 120mm side device that's 35mm tall will require 136-140mm of width and 51-55mm of height to safely enclose, so be sure to compensate for the extra size requirements when planning on rack-mounting devices.

> [!TIP]
> Half-, third-, and quarter-width cages will automatically include right-angle ears on one or both sides to allow partial-width cages to be bolted together to become a single unit the full width of the rack, so make sure to change the [**tap or heat set holes**](#tap_or_heat_set_holes) setting to select the fasteners to use to bolt these together - Ideally, select a clearance screw size for one side and the corresponding threading or insert size for the other.  

<a id="tap_or_heat_set_holes" />**tap or heat set holes**  
This setting determines the sizes of holes CageMaker PRCG creates for bolting partial-widths or split cages together. By default, the setting is 5.25mm, which is a close-tolerance clearance fit for M5. When choosing hardware for bolt-together half- and third-width cages, it's a good idea to select the desired bolt size's clearance fit for one side and the corresponding bolt size's tapping or heat-set insert diameter for the other side. When selecting hardware for split cages, CageMaker PRCG will automatically apply the close-tolerance clearance size to the tabs that bolt the cage halves together and use this setting for the tab-slot side.  
<img width="982" height="276" src="https://github.com/user-attachments/assets/7b15502a-5e5c-4f1b-b415-482d52e36e48" />

> [!TIP]
> Ensure the proper hardware is selected *before* rendering the completed cage object! If this is properly configured, holes for hardware should need minimal or no chasing with a drill, except in cases where the hole in the printed cage isn't adequately round because of how 3D printers handle holes on the same plane as the build plate.

> [!TIP]
> If the [**add alignment pin holes**](#add_alignment_pin_holes) option is enabled, alignment pin holes will be added to the  bolt-together ears below each bolt hole.

<a id="add_alignment_pin_holes" />**add alignment pin holes**  
This setting will enable the addition of 1.75mm holes along mating surfaces for bolt-together and split cages, into which short lengths of filament can be inserted to act as alignment pins or dowels. This makes aligning the front (faceplate) of multiple cages or a multi-part cage assembly much easier.  
<img width="470" height="315" src="https://github.com/user-attachments/assets/840c8841-1b47-48a2-a96c-32817861c681" />

> [!NOTE]
> The holes will probably need to be chased to ensure proper size and roundness. The ideal drill bit size for this is to start with a #51 bit (1.702mm) and follow with a #50 bit (1.78mm) if needed. The holes are 5mm deep, so segments of filament used as alignment pins need only be around 8-10mm long.

<a id="allow_half_heights" />**allow half heights**  
This setting will instruct CageMaker PRCG to allow half-unit-height (0.5U or 7/8" or 22.225mm) multiples for cage heights instead of insisting on full units. This can make more compact racks, especially for mini (10") and micro (6"/7") rack setups where the equipment in the rack is generally significantly smaller than typical equipment in a 19" rack. This makes completed cages asymmetrical vertically, however, but two half-unit-multiple cages can be mounted one above the other by flipping one of the two so that the stacked cages' half-holes meet.  
<img width="628" height="298" src="https://github.com/user-attachments/assets/6ba8ab67-4908-4c64-9ac4-8358c6be861d" />

&nbsp;

### Faceplate Options

Everything in a rack hangs off a faceplate.

<a id="faceplate_only" />**faceplate only**  
:new: *NEW in version 0.40*  
CageMaker PRCG can generate faceplates without a cage to hold a device, which is helpful for creating "blanks" or faceplates to hold things like cooling fans. Since CageMaker PRCG normally determines heights automatically based on the size of the device, this setting instructs CageMaker PRCG to generate a faceplate without a cage and sets the height to the given number of units.  
<img width="357" height="314" src="https://github.com/user-attachments/assets/a7dea10e-1f41-405a-b889-bf17eb6e36d3" />

> [!NOTE]
> When using this option along with faceplate modifications, keep in mind that the faceplate modifications CageMaker PRCG generates are *not* horizontally centered on the faceplate.

<a id="heavy_device" />**heavy device**  
This setting determines the thickness of the surfaces generated by CageMaker PRCG. By default, this is 4mm, but for heavier devices this setting can increase that value to 5mm or 6mm. Note that while this will make a stronger cage, it will also consume more filament and take longer to print.  
<img width="626" height="299" src="https://github.com/user-attachments/assets/0de85ebb-e73d-4a8b-9992-bfd9ac154d9a" />

<a id="narrow_edge_centered_holes" />**narrow edge centered holes**  
:new: *NEW in version 0.40*  
Some subrack systems employ additional screws to retain modules in special rack cages. This setting enables the generation of the corresponding screw holes along the narrower edges of the cage's faceplate opening. The holes are aligned with the edges of the faceplate opening and automatically include tabs that protrude into the opening.  
<img width="378" height="316" src="https://github.com/user-attachments/assets/ca0878de-5db3-4ac6-8700-d03ae61da9c4" />

> [!TIP]
> Select the hardware size to suit the hardware to be used to secure the subrack module. Hole and tab sizes are automatically scaled to suit.

<a id="edge_corner_holes" />**edge corner holes**  
:new: *NEW in version 0.40*  
Some subrack systems employ additional screws to retain modules in special rack cages. This setting enables the generation of the corresponding screw holes in each corner of the cage's faceplate opening. The holes are aligned with the edges of the faceplate opening and automatically include tabs that protrude into the opening.  
<img width="383" height="315" src="https://github.com/user-attachments/assets/9477cb26-aba5-4a62-9d1f-a373843b5c7f" />

> [!TIP]
> Select the hardware size to suit the hardware to be used to secure the subrack module. Hole and tab sizes are automatically scaled to suit.

<a id="faceplate_rounded_corners" />**faceplate rounded corners**  
:new: *NEW in version 0.40*  
Since some devices have rounded corners, this option instructs CageMaker PRCG to round the corners of the faceplate opening. The ventilation opening in the bottom of the cage is also reduced in size so that the bottom edges of the device will be supported.  
<img width="384" height="313" src="https://github.com/user-attachments/assets/995cebd1-79ee-43c4-ade6-60feb44c0f07" />

> [!NOTE]
> This only affects the faceplate - it does not round the inside corners of the cage proper. It may be necessary to enable the [**extra support**](#extra_support) and/or the [**make bottom a shelf**](#make_bottom_a_shelf) options to more fully support the device depending on how it is shaped.

> [!TIP]
> Use a radius gauge to determine the proper setting for this option, as an incorrect setting could produce an initially unusable cage that requires modification.

<a id="reinforce_faceplate" />**reinforce faceplate**  
This setting enables the addition of right-angle reinforcing ribs along the top and bottom of the back side of the faceplate, above and below the cage. This stiffens the faceplate against rotational forces from the cantilevering effect of suspending a weight out from a flat plane. When the cage is a partial width, the ribs will extend from the folded ears to form a box-like structure.  
<img width="625" height="282" src="https://github.com/user-attachments/assets/9cd39164-ec6e-46c5-bf79-8e6d7d4d09cb" />

> [!IMPORTANT]
> While CageMaker PRCG does automatically position the reinforcing ribs to clear rack rails and avoid hardware on bolt-together ears on partial-width cages, there may be interference issues that require some modifications such as trimming for fastener clearance.

<a id="add_retention_lip" />**add retention lip**  
When this setting is enabled, CageMaker PRCG will generate a 1mm "lip" around the perimeter of the faceplate to act as a retainer for the device in the cage. This should produce a tight friction fit during insertion, and help hold the device in the cage. To compensate for this, the cage will be generated 1mm deeper and the device recessed into the cage accordingly.  
<img width="775" height="337" src="https://github.com/user-attachments/assets/1fea42da-4a72-4d51-8c96-e6bc038157a3" />

&nbsp;

### Cage Options

The "cage" is the part that actually holds a device. These settings customize the cage(s) generated by CageMaker PRCG.

<a id="cage_horizontal_offset" />**cage horizontal offset**  
This setting "scoots" the cage proper to one side of the faceplate. A ZERO value places the cage at the dead center horizontally, positive values move it toward the right side, and negative to the left.  
<img width="941" height="304" src="https://github.com/user-attachments/assets/978bce45-9d00-49b6-a5ef-f2a3dd07a353" />

> [!IMPORTANT]
>CageMaker PRCG enforces clearance reservations for mounting, which for EIA-310 compliant racks is a 5/8" or 15.875mm mount space on either side of the faceplate. Moving a cage too far to one side so that it enters this zone will trigger a "sanity check" that will reposition the cage back at horizontal center and display a warning message.

> [!TIP]
> Shifting a cage to one side can open up free space for modifications such as adding Keystone receptacles or case fans.

<a id="cage_vertical_offset" />**cage vertical offset**  
This setting "scoots" the cage proper to the top or bottom edge of the faceplate. A ZERO value places the cage at the dead center vertically, positive values move it toward the top edge, and negative to the bottom. Similar to its horizontal counterpart, but in the vertical axis.  
<img width="934" height="293" src="https://github.com/user-attachments/assets/86825f7f-e274-42df-88a8-09a89eeebb5b" />

> [!IMPORTANT]
> CageMaker PRCG will not allow offsets that push the cage and its support structure past the edge of the faceplate. Moving a cage too far will trigger a "sanity check" that will reposition the cage back at vertical center and display a warning message.

<a id="make_bottom_a_shelf" />**make bottom a shelf**  
When enabled, the bottom of the cage is generated as a solid shelf instead of being open for ventilation.  
<img width="333" height="303" src="https://github.com/user-attachments/assets/6275c4db-5d0b-4ac0-b03d-0223e196730f" />

<a id="make_sides_solid" />**make sides solid**  
:new: *NEW in version 0.40*  
When enabled, the sides of the cage are generated as solid walls instead of being open for ventilation. Couple this with [**make bottom a shelf**](#make_bottom_a_shelf) for extra rigidity.  
<img width="384" height="314" src="https://github.com/user-attachments/assets/95301673-0098-4d2e-8dcf-b0e6edbe577e" />

<a id="extra_support" />**extra support**  
This setting enables the addition of an extra set of support ribs on the top and bottom of the cage, reinforcing it for heavier devices or devices that might cause cantilevering issues due to excessive depth relative to its other dimensions.  
<img width="625" height="299" src="https://github.com/user-attachments/assets/be181a16-91f4-4bf0-95b0-04449a6d77d7" />

&nbsp;

### Additional Faceplate Modifications

Faceplates can be modified to add things like Keystone receptacles, cooling fans, and pushbuttons.

<a id="mod_one_type" />**mod one type**  
Select a port, connector, or mounting point to add to the cage.

As of this version, the following options are available:
* A single Keystone module receptacle;
* Two Keystone module receptacles, side-by-side;
* Two Keystone module receptacles, stacked vertically;
* Three or four Keystone module receptacles, side-by-side;
* Four Keystone module receptacles in a two-by-two arrangement;
* Six Keystone module receptacles in a three-wide-by-two-tall arrangement;
* :new: *NEW in version 0.40* :: Eight Keystone module receptacles in a four-wide-by-two-tall arrangement;
* One 30mm case fan;
* One 40mm case fan;
* :new: *NEW in version 0.40* :: Two 30mm or 40mm case fans, side-by-side;
* One 60mm case fan (requires at least 1.5U of height);
* One 80mm case fan (requires at least 2U of height);
* One 92mm case fan (requires at least 2.5U of height);
* One 120mm case fan (requires at least 3U of height);
* One 140mm case fan (requires at least 3.5U of height);
* :new: *NEW in version 0.40* :: A single 10mm, 12mm, 16mm, or 19mm pushbutton or panel-mount indicator light.  
<img width="914" height="248" src="https://github.com/user-attachments/assets/e36bab2b-1eb1-4fa3-8d88-eff51c494a5c" />

<a id="mod_one_offset" />**mod one offset**  
Sets the horizontal position for the port, connector, or mounting point, relative to the center of the faceplate. If this is left at zero, CageMaker PRCG will attempt to place it automatically to one side of the cage if there is sufficient room to do so.  
<img width="407" height="221" src="https://github.com/user-attachments/assets/8a2bb9e2-9034-4b8b-b98d-d88190c413d5" />

> [!IMPORTANT]
> Mod two's settings are similar to mod one's.

> [!IMPORTANT]
> When using CageMaker PRCG to generate a faceplate without a cage (by enabling the [**faceplate only**](#faceplate_only) option), please note that these are not centered on the faceplate due to the way CageMaker PRCG checks for clearances.

&nbsp;

### Rarely-Changed Options

As the name implies, settings in this section should not need to be changed under most circumstances.

<a id="device_clearance" />**device clearance**  
This setting adds a small amount of clearance (1mm by default) to the above measurements so as to make the resulting cage a slip-fit without being too tight to allow inserting the device. This permits adding a little compensation for slight deviations in dimensional accuracy in the 3D printer.

<a id="faceplate_radius" />**faceplate radius**  
This setting determines whether the faceplate will have rounded or sharp corners.

<a id="cutout_radius" />**cutout radius**  
This setting determines whether the side/top/bottom cutouts have rounded corners, and if so, how round. As a general rule there should be no reason to change this from the default.

<a id="snap_fit_tolerance" />**snap fit tolerance**  
This setting adjusts the sockets on the back of the faceplate when printing the cage and faceplate separately.

<a id="this_fn" />**this fn**  
This sets the facet count of all curved surfaces. Higher values make for smoother curves but *significantly* increase render time and can slow the script down horribly.

&nbsp;
