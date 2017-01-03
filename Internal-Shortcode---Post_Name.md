> - [Description](#description)
> - [Usage](#usage)
> - [Return](#return)
> - [Examples/Sample](#examples)
> - [Source](#source)
> - [Additional Resources](#additional-resources)

# Description #

Adds the Post Slug.

# Usage #

`[post_name]`

# Return #

(_string_) WP_Post->post_name.

# Examples/Sample #

# Source #

    /**
     * Post Name Shortcode
     * 
     * Desc: Adds the Post Slug from WP_Post->post_name.
     * 
     * 1. Add to return the Post Post_Name.  
     * 2. Return string.  
     * 
     * @since 0.4.0
     * 
     * @param array $atts {}.
     * @return array Post->Name/Slug.
     */
    public function post_name($atts)
    {
        //INIT
        $atts_value = shortcode_atts( array() , $atts, 'post_name');
        $return_str = '';
        
        //STEP 1
        $return_str .= $this->_post->post_name;
        
        //STEP 2
        return $return_str;
    }

# Additional Resources #