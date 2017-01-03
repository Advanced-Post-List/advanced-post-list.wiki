> - [Description](#description)
> - [Usage](#usage)
> - [Return](#return)
> - [Examples/Sample](#examples)
> - [Source](#source)
> - [Additional Resources](#additional-resources)

# Description #

Adds the post/page modified date & time as GMT timezone. 

# Usage #

`[post_modified_gmt format="m-d-Y"]`

# Params #

#### format ####
(string) (optional) Format used via PHP.

# Return #

(_string_) WP_Post Post_Modified_GMT.

# Examples/Sample #

### Example 1 ###

	[post_modified_gmt format="m-d-Y"]

**Returns**

`9-27-2016`

# Source #

File: [advanced-post-list/includes/class/apl_shortcodes.php](https://github.com/EkoJr/wp-advanced-post-list/blob/dev/advanced-post-list/includes/class/apl_shortcodes.php "APL Shortcodes")

    /**
     * Post Date Modified GMT Shortcode. 
     * 
     * Desc: Adds the post/page modified date GMT.
     * 
     * 1. Get & Add to return Post's Formatted Modified Date GMT.  
     * 2. Return string. 
     * 
     * @since 0.1.0
     * @version 0.4.0 - Changed to Class function, and uses WP's built-in
     *                  functions for setting default attributes & do_shortcode().
     * 
     * @link http://php.net/manual/en/function.date.php
     * 
     * @param array $atts {
     *      
     *      Shortcode Attributes.
     *      
     *      @type string $format Used to format date via PHP function.
     *      
     * }
     * @return string Post Modified GMT.
     */
    public function post_modified_gmt($atts)
    {
        //INIT
        $atts_value = shortcode_atts( array(
            'format' => 'm-d-Y'
        ), $atts, 'post_date');
        $return_str = '';
        
        //STEP 1
        $return_str .= mysql2date($atts_value['format'], $this->_post->post_modified_gmt);
        
        //STEP 2
        return $return_str;
    }

# Additional Resources #

[PHP Date/Time Function](http://php.net/manual/en/function.date.php "PHP Date - Manual") - Describes the format used in APL.

## Related ##

- **[\[post_date\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Date%5D "Internal Shortcode | [Post_Date]")** - WP_Post Date/Time.
- **[\[post_date_gmt\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Date_GMT%5D "Internal Shortcode | [Post_Date_GMT]")** - WP_Post Date/Time GMT.
- **[\[post_modified\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Modified%5D "Internal Shortcode | [Post_Modified]")** - WP_Post Modified Date/Time.