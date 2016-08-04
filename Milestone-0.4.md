# Milestone 0.4

It is currently loosely planned out, but this version will more than likely include a database update (**DB^**) to include additional variables for saved presets.

General List
* (Internal) Shortcodes
	* Create/Use a Class Object for call functions.
	* Enhance shortcode params RegEx to handle individual params better.
* Filter
	* **DB^** Create Class APL_Filter
	* **DB^** Time & Date preset settings
* Design
	* **DB^** Create Class APL_Design (or Style?)
* **DB^** Update APLPresetObj and/or APLPresetDbObj to save ID names for Filter and Design
* (Possibly) Update UI to have separate WP Menu tabs
* Admin UI
	* Follow WP's Default Style
	* Create WP Dashboard Side Menu
		* Dashboard
		* Database (All Presets)
		* Add New 
			* Preset
				* Create Filter
				* Preview
			* Create Design
		* General Settings

## (Internal Shortcodes) ##

This would mark the last of the original code from Kalin's Post List. The plan was to first get operations with WP_Query added to APL, which was achieved in 0.3 version, and opened the plugin to a few more features that have or will be added.

#### Implementation ####

**Create/Use a Class Object**
A Class/Object for these shortcodes (APLShortcodes) and APLCallback Class are related in terms of concept, and may want to combine the two. Also, APLDesign Class will be dependent, but may not all 3 in 1.

**Enhance shortcode params RegEx**

## Filter ##

#### Implementation ####

## Design ##

#### Implementation ####

## Admin UI/Menu ##

First start off with the filter and design in one page (Add New Preset) as before, but stage the plugin to allow future plans for supported users to add a sub-menu to create saved designs. Which can then be used in combination with the filter settings to add a new preset post list.

#### Implementation ####