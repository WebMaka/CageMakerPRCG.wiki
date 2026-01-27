_[Back to Cagemaker PRCG (Parametric Rack Cage Generator) Wiki - Home](Home)_

---

_**Configuration Options**_

CageMaker PRCG has a veritable boatload of options for generating useful rack cages. This page explains each of them in detail, and where possible, includes pictures to show the results of enabling or tweaking them.

CageMaker PRCG includes a number of safeguards to make it harder to accidentally create a cage that cannot fit into a rack that reasonably follows the EIA-310 standard for 19" racks, which are also very popular dimensional requirements for 6" and 7" microracks as well as 10" miniracks. If setting an option would result in a cage that "breaks" fitment rules, the script will display a warning in the render preview and send text detailing the issue into the console.  
<img width="471" height="576" src="https://github.com/user-attachments/assets/e73ff78e-dceb-48ce-9aad-1184787a5953" />

The typical dimensional, fitment, and sizing rules this script follows are summed up here:
<img width="960" height="408" src="https://github.com/user-attachments/assets/f6e1ab54-6d89-4496-96df-bff2017f73a4" />  
Dimensions for 6"/7" racks follow those for 10", with the obvious reduction of overall outer width.

&nbsp;

## Important Notes On Viewing Angles

By default, CageMaker PRCG designs cages to be printed faceplate-down, and this orientation means that the viewing angle
in OpenSCAD (and by extension, OpenSCAD Playground) will be as though looking at the cage from behind and above its "top" side.
Starting with version 0.4, when the **show ruler** option is enabled, a marker to indicate which edge is "top" will be shown
to make it easier to determine "up" and "down" as cages are both vertically and horizontally symmetrical by default and only 
become asymmetrical by enabling or modifying some options.

&nbsp;

## Individual Options

### Target Device Dimensions

These settings determine the size of the cage CageMaker PRCG creates, and should be set to the dimensions of the device to be caged.

**device depth** :: The depth (front-to-back) of the device, in mm.

**device width** :: The width (left-to-right) of the device, in mm.

**device height** :: The height (top-to-bottom) of the device, in mm. This should EXclude any plastic or rubber feet on the bottom of the device, which should be removed.

**device clearance** :: This setting adds a small amount of clearance (1mm by default) to the above measurements so as to make the resulting cage a slip-fit without being too tight to allow inserting the device. This permits adding a little compensation for slight deviations in dimensional accuracy in the 3D printer.

IMPORTANT: Please be aware that CageMaker PRCG will automatically adjust final cage sizes to accommodate the size of the device to be caged. Height is automatically scaled by rack "units," where each "unit" of height is 1.75" or 44.45mm. (Enabling the **allow half heights** option will change the height scaling to instead be multiples of 7/8" or 22.225mm.) Width is also adjusted where necessary, and especially so for half- and third-width cages - if a device is too wide to fit in a third-cage the script will try half-width then full-width, and if a device is too wide to fit into a half-width cage the script will switch to full-width. Really wide devices will be pushed over to the 19" size.

*NEW IN 0.3* :: **number of devices** :: This setting creates multiple copies of the cage for the given device dimensions, stacked side-by-side and separated by a wall. This is useful for situations where a cage is needed to hold more than one of the same device, such as a cluster of Raspberry Pis or other SBCs.  
<img width="504" height="304" src="https://github.com/user-attachments/assets/f9a69815-8d6a-4cd9-b9cc-91261c27ea0f" />

IMPORTANT: For smaller devices such as tiny-form-factor SBCs like a Raspberry Pi, swap the **device_height** and **device_width** setting values so that the devices are rotated 90 degrees, effectively standing them upright on their sides.


### Rack Settings

These settings tell CageMaker PRCG what rack it should generate cages to fit, when possible.

**rack cage width** :: This determines the target size of the rack into which the cage is to be mounted. 6", 7", 10", and 19" will generate cages whose faceplates will cover the full rack width , 5" is a half-width cage for 10" racks, 6.33" is a third-width cage for 19" racks, and 9.5" is a half-width cage for 19" racks. Half- and third-width cages will automatically include right-angle ears on one or both sides to allow partial-width cages to be bolted together to become a single unit the full width of the rack, so make sure to change the **tap or heat set holes** setting to select the fasteners to use to bolt these together - Ideally, select a clearance screw size for one side and the corresponding threading or insert size for the other.  
<img width="942" height="307" src="https://github.com/user-attachments/assets/30e599c2-2214-42df-8c04-e141a8aec3f7" />

IMPORTANT: CageMaker PRCG will automatically scale this setting to accommodate a device that is too large to fit within the selected size, and will display a warning message in the console if this is the case. Be aware that the support structure to hold the device will add 16-20mm to its dimensions depending on the current **heavy device** setting, so a 120mm side device that's 35mm tall will require 136-140mm of width and 51-55mm of height to safely enclose, so be sure to compensate for the extra size requirements when planning on rack-mounting devices.

**allow half heights** :: This setting will instruct CageMaker PRCG to allow half-unit-height (0.5U or 7/8" or 22.225mm) multiples for cage heights instead of insisting on full units. This can make more compact racks, especially for mini (10") and micro (6"/7") rack setups where the equipment in the rack is generally significantly smaller than typical equipment in a 19" rack. This makes completed cages asymmetrical vertically, however, but two half-unit-multiple cages can be mounted one above the other by flipping one of the two so that the stacked cages' half-holes meet.  
<img width="628" height="298" src="https://github.com/user-attachments/assets/6ba8ab67-4908-4c64-9ac4-8358c6be861d" />

### Rulers/Guides

**show ruler** :: This setting will enable or disable the display of a measured ruler (graduated in millimeters) that will help in determining offsets for the cage proper, which by default is both vertically and horizontally centered within the rack space but can be moved to either side without changing its internal dimensions. This ruler is only visible when previewing the rack cage - it is automatically removed when viewing a split cage or rendering the cage to create a 3D-printable object.  
<img width="754" height="367" src="https://github.com/user-attachments/assets/9137ff36-bb18-4add-82e0-d07248db9d7a" />

**show build outline** :: Related to the **show ruler** setting above, this setting will enable a cubic outline of the size of the given volume in millimeters. This serves as a guide for the 3D printer's build area, and is displayed when the ruler is enabled and subsequently is automatically disabled when rendering the cage, but unlike the ruler it is still displayed when the **split cage into two halves** option is enabled. Setting this to zero disables the build outline regardless of whether the ruler is enabled.  
<img width="619" height="296" src="https://github.com/user-attachments/assets/4e02e242-ff00-40c7-95d7-351c980f19a2" />

IMPORTANT: The outline assumes a truly cubic build volume and not a rectangular cuboid with differing axis lengths. Many printers have non-cubic build areas, with a Z axis that may be taller or shorter than the size of the "footprint" of the build plate. Plan accordingly when designing cages so that the cage's printed height does not exceed the printer's Z-axis print capability - to assist in managing this, the Z-axis height required for printing the cage is shown when **show ruler** is enabled.

### Cage Options

**tap or heat set holes** :: This setting determines the sizes of holes CageMaker PRCG creates for bolting partial-widths or split cages together. By default, the setting is 5.25mm, which is a close-tolerance clearance fit for M5. When choosing hardware for bolt-together half- and third-width cages, it's a good idea to select the desired bolt size's clearance fit for one side and the corresponding bolt size's tapping or heat-set insert diameter for the other side. When selecting hardware for split cages, CageMaker PRCG will automatically apply the close-tolerance clearance size to the tabs that bolt the cage halves together and use this setting for the tab-slot side.

IMPORTANT: Ensure the proper hardware is selected before rendering the completed cage object! If this is properly configured, holes for hardware should need minimal or no chasing with a drill except in cases where the hole in the printed cage isn't adequately round because of how 3D printers handle holes on the same plane as the build plate.

**cage horizontal offset** :: This setting "scoots" the cage proper to one side of the faceplate. A ZERO value places the cage at the dead center horizontally, positive values move it toward one side, and negative to the other.  
<img width="941" height="304" src="https://github.com/user-attachments/assets/978bce45-9d00-49b6-a5ef-f2a3dd07a353" />

IMPORTANT: CageMaker PRCG enforces clearance reservations for mounting, which for EIA-310 compliant racks is a 5/8" or 15.875mm mount space on either side of the faceplate. Moving a cage too far to one side so that it enters this zone will trigger a "sanity check" that will reposition the cage back at center and display a warning message.

IMPORTANT: Shifting a cage to one side can open up free space for modifications such as adding Keystone receptacles or case fans.

**cage vertical offset** :: This setting "scoots" the cage proper to the top or bottom edge of the faceplate. A ZERO value places the cage at the dead center vertically, positive values move it toward one edge, and negative to the other. Similar to its horizontal counterpart, but in the vertical axis. (Note that "up" is subjective in this context. )  
<img width="934" height="293" src="https://github.com/user-attachments/assets/86825f7f-e274-42df-88a8-09a89eeebb5b" />

IMPORTANT: CageMaker PRCG enforces clearance reservations for mounting, which for EIA-310 compliant racks is a 5/8" or 15.875mm mount space on either side of the faceplate. Moving a cage too far to one side so that it enters this zone will trigger a "sanity check" that will reposition the cage back at center and display a warning message.

*NEW IN 0.3* :: **make bottom a shelf** :: When enabled, the bottom of the cage is generated as a solid shelf instead of being open for ventilation.  
<img width="333" height="303" src="https://github.com/user-attachments/assets/6275c4db-5d0b-4ac0-b03d-0223e196730f" />

**heavy device** :: This setting determines the thickness of the surfaces generated by CageMaker PRCG. By default, this is 4mm, but for heavier devices this setting can increase that value to 5mm or 6mm. Note that while this will make a stronger cage, it will also consume more filament and take longer to print.  
<img width="626" height="299" src="https://github.com/user-attachments/assets/0de85ebb-e73d-4a8b-9992-bfd9ac154d9a" />

**extra support** :: This setting enables the addition of an extra set of support ribs on the top and bottom of the cage, reinforcing it for heavier devices or devices that might cause cantilevering issues due to excessive depth relative to its other dimensions.  
<img width="625" height="299" src="https://github.com/user-attachments/assets/be181a16-91f4-4bf0-95b0-04449a6d77d7" />

**reinforce faceplate** :: This setting enables the addition of right-angle reinforcing ribs along the top and bottom of the back side of the faceplate, above and below the cage. This stiffens the faceplate against rotational forces from the cantilevering effect of suspending a weight out from a flat plane. When the cage is a partial width, the ribs will extend from the folded ears to form a box-like structure.  
<img width="625" height="282" src="https://github.com/user-attachments/assets/9cd39164-ec6e-46c5-bf79-8e6d7d4d09cb" />

IMPORTANT: While CageMaker PRCG does automatically position the reinforcing ribs to clear rack rails and avoid hardware on bolt-together ears on partial-width cages, there may be interference issues that require some modifications such as trimming for fastener clearance.

**split cage into two halves** :: This setting instructs CageMaker PRCG to split the completed cage into two pieces and add tabs and corresponding slots to enable bolting the pieces together. Note that the split will happen at the center of the cage proper, even if its offset value has been changed and the cage is off-center relative to the faceplate, and if the **extra support** option is enabled the split will also be along the center of those extra support structures. This allows printing cages on 3D printers with smaller build volumes - a 2U tall, 200mm deep, full-width cage for a 10" rack can be printed within a build volume of 220mm.  
<img width="625" height="300" src="https://github.com/user-attachments/assets/4312ec76-6f31-4924-b0d3-f778097efe29" />  
This option pairs very well with **add alignment pin holes** as well as **extra support**.

IMPORTANT: This is a tab-fits-into-slot style arrangement, and while the tabs are slightly undersized so as to fit into the corresponding slots, some modifications such as sanding may be required.

IMPORTANT: Make sure to change the **tap or heat set holes** setting to select the fasteners to use to bolt these together. If a tapped or heat-set hole size is selected, it will be used for the holes in the slots into which the tabs fit, but the holes in the tabs will be whatever the close-fit clearance size is for the selected fastener's thread size. For example, if "M5 tapped (4.4mm hole)" is selected, the slot holes will be that size and the corresponding tab holes will automatically be set to "M5 clearance (5.25mm hole)". Selecting a clearance hole size will use that hole size for both tabs and slots.

IMPORTANT: Enabling this option overrides the **print_cage_separately** setting.

*NEW IN 0.3* :: **print cage separately** :: This setting will trigger the separation of the cage proper from the faceplate, with the cage being flipped upside-down and placed next to the faceplate. This substantially reduces print time and filament consumption (by around 15% and 25%, respectively, for the default cage settings) but makes an overall weaker cage that has to be assembled prior to use. The two parts can be assembled with adhesive but should be held together at least initially with 1.75mm filament segments as pins or (better) M2 screws - holes are generated in both parts for this purpose.

<img width="338" height="309" src="https://github.com/user-attachments/assets/fef5aa68-14ad-4a9c-9094-32fc5b40ecdd" />

IMPORTANT: The **snap fit tolerance** setting adjusts the sizing of the sockets on the back of the faceplate into which the cage's legs will attach. This should be a snug fit but not so tight that assembly is difficult.

IMPORTANT: Enabling **split cage into two halves** overrides this setting.

*NEW IN 0.3* :: **add retention lip** :: When this setting is enabled, CageMaker PRCG will generate a 1mm "lip" around the perimeter of the faceplate to act as a retainer for the device in the cage. This should produce a tight friction fit during insertion, and help hold the device in the cage. To compensate for this, the cage will be generated 1mm deeper and the device recessed into the cage accordingly.

**add alignment pin holes** :: This setting will enable the addition of 1.75mm holes along mating surfaces for bolt-together and split cages, into which short lengths of filament can be inserted to act as alignment pins or dowels. This makes aligning the front (faceplate) of multiple cages or a multi-part cage assembly much easier.  
<img width="622" height="298" src="https://github.com/user-attachments/assets/123a258b-fbe1-4cf1-9ad3-e6ea1a39acc9" />

IMPORTANT: The holes will probably need to be chased to ensure proper size and roundness. The ideal drill bit size for this is to start with a #51 bit (1.702mm) and follow with a #50 bit (1.78mm) if needed. The holes are 5mm deep, so segments of filament used as alignment pins need only be around 8-10mm long.

### Additional Faceplate Modifications

These settings add new ports, connectors, or mounting points to the faceplate.

**mod one type** :: Select a port, connector, or mounting point to add to the cage.

As of this version, the following options are available:
* A single Keystone module receptacle;
* Two Keystone module receptacles, side-by-side;
* Two Keystone module receptacles, stacked vertically;
* Three Keystone module receptacles, side-by-side;
* Four Keystone module receptacles in a two-by-two arrangement;
* Six Keystone module receptacles in a three-wide-by-two-tall arrangement;
* One 30mm case fan;
* One 40mm case fan;
* One 60mm case fan (requires at least 2U of height);
* One 80mm case fan (requires at least 2U of height).  
<img width="914" height="248" src="https://github.com/user-attachments/assets/e36bab2b-1eb1-4fa3-8d88-eff51c494a5c" />

**mod one offset** :: Sets the horizontal position for the port, connector, or mounting point, relative to the center of the faceplate. If this is left at zero, CageMaker PRCG will attempt to place it automatically to one side of the cage if there is sufficient room to do so.  
<img width="407" height="221" src="https://github.com/user-attachments/assets/8a2bb9e2-9034-4b8b-b98d-d88190c413d5" />

IMPORTANT: Mod two's settings are similar to mod one's.

### Rarely-Changed Options

As the name implies, settings in this section should not need to be changed under most circumstances.

**faceplate radius** :: This setting determines whether the faceplate will have rounded or sharp corners.

**cutout radius** :: This setting determines whether the side/top/bottom cutouts have rounded corners, and if so, how round. As a general rule there should be no reason to change this from the default.

*NEW IN 0.3* :: **snap fit tolerance** :: This setting adjusts the sockets on the back of the faceplate when printing the cage and faceplate separately.

**this fn** :: This sets the facet count of all curved surfaces. Higher values make for smoother curves but _significantly_ increase render time and can slow the script down horribly.

