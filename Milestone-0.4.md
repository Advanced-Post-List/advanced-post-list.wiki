# Milestone 0.4

It is currently loosely planned out, but given that this version is a subversion update (0.X^.0), it is likely to include a database update (**DB^**).

General List

- (Internal) Shortcodes
	- Create/Use a Class Object for call functions.
	- Enhance shortcode params RegEx to handle individual params better.
- Filter
	- Create Class APL_Filter. **DB^**
	- Time & Date preset settings. **DB^**
	- Include Authors from Current Page. [#19](https://github.com/EkoJr/wp-advanced-post-list/issues/19) **DB^**
- Design
	- Create Class APL_Design (or Style?) [#9](https://github.com/EkoJr/wp-advanced-post-list/issues/9 "APLDesign") **DB^**
- Update APLPresetObj and/or APLPresetDbObj to save ID names for Filter and Design **DB^**
	- **[Prep Feature]** Start back-end development for being able to configure Presets with already created Designs and/or Filters.
- Admin UI
	- Follow WP's Default Style
	- Create WP Dashboard Side Menu [#10](https://github.com/EkoJr/wp-advanced-post-list/issues/10)
		- Dashboard
		- Database (All Presets)
		- Add New 
			- Preset
				- Create Filter
				- Preview
			- Create Design
		- General Settings
- Internalization & Localization (Translation Support) [#6](https://github.com/EkoJr/wp-advanced-post-list/issues/6)


## (Internal Shortcodes) ##

This would mark the last of the original code from Kalin's Post List. The plan was to first get operations with WP_Query added to APL, which was achieved in 0.3 version, and opened the plugin to a few more features that have or will be added.

#### Implementation ####

**Create/Use a Class Object**
Add a new Class/Object for these shortcodes (APLShortcodes), and combine APLCallback Class since the two are relative, and may want to combine the two. Also, APLDesign Class will be dependent (or vice versa?), but likely wont add all 3 objects into 1.

**Enhance shortcode params RegEx**
Currently, params used in internal shortcodes are read from beginning to end. Meaning if you need to use a param, you have to write the prior params first before adding the param needed.

## Filter ##

#### Implementation ####

## Design ##

#### Implementation ####

## Admin UI/Menu ##

First start off with the filter and design in one page (Add New Preset) as before, but stage the plugin to allow future plans for supported users to add a sub-menu to create saved designs. Which can then be used in combination with the filter settings to add a new preset post list.

#### Implementation ####