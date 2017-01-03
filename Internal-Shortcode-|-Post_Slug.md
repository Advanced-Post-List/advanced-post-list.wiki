> - [Description](#description)
> - [Usage](#usage)
> - [Return](#return)
> - [Examples/Sample](#examples)
> - [Source](#source)
> - [Additional Resources](#additional-resources)

# Description #

Adds the Post Slug (post_name). Alias to [post_name]

# Usage #

`[post_slug]`

# Return #

(_string_) WP_Post->Post_Name.

# Examples/Sample #

# Source #

File: [advanced-post-list/includes/class/apl_shortcodes.php](https://github.com/EkoJr/wp-advanced-post-list/blob/dev/advanced-post-list/includes/class/apl_shortcodes.php#L175-L183 "APL Shortcodes")

    /**
     * Post Slug Shortcode
     * 
     * Desc: Adds the Post Slug from WP_Post->post_name.
     * 
     * 1. Add to return the Post Post_Name.  
     * 2. Return string.  
     * 
     * @since 0.4.0
     * 
     * @param array $atts
     * @return string Post->post_name.
     */
    public function post_slug($atts)
    {
        //INIT
        $atts_value = shortcode_atts( array() , $atts, 'post_slug');
        $return_str = '';
        
        //STEP 1
        $return_str .= $this->_post->post_name;
        
        //STEP 2
        return $return_str;
    }

# Additional Resources #