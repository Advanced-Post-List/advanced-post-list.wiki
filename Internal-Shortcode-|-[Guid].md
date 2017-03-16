> - [Description](#description)
> - [Usage](#usage)
> - [Return](#return)
> - [Examples/Sample](#examples)
> - [Source](#source)
> - [Additional Resources](#additional-resources)

# Description #

Adds the post/page unique url (aka Guid). WP's Default URL (.com/?p=396). 

It is usually preferred to use [\[post_permalink\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Permalink%5D "Internal Shortcode | [Post_Permalink]") structure.

# Usage #

`[post_guid]`

# Return #

(_string_) WP_Post Guid.

# Examples/Sample #

### Example 1 ###

	[guid]

**Returns**

`http://example.com/?p=123`

# Source #

File: [advanced-post-list/includes/class/apl_shortcodes.php](https://github.com/EkoJr/wp-advanced-post-list/blob/dev/advanced-post-list/includes/class/apl_shortcodes.php "APL Shortcodes")

    /**
     * Post Guid (WP Default URL) Shortcode. 
     * 
     * Desc: Adds the post/page Guid. WP's Default URL (.com/?p=396).
     * 
     * 1. Add to return Post's Guid.  
     * 2. Return string. 
     * 
     * @since 0.1.0
     * @version 0.4.0 - Changed to Class function, and uses WP's built-in
     *                  functions for setting default attributes & do_shortcode().
     * 
     * @param array $atts {}.
     * @return string Post Guid.
     */
    public function guid($atts)
    {
        //INIT
        $atts_value = shortcode_atts( array() , $atts, 'post_guid');
        $return_str = '';
        
        //STEP 1
        $return_str .= $this->_post->guid;
        
        //STEP 2
        return $return_str;
    }

# Additional Resources #

## Related ##

**[\[post_permalink\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Permalink%5D "Internal Shortcode | [Post_Permalink]")** - WP Default URL.