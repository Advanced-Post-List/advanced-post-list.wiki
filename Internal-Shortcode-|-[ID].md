(__TOC__)

> - [Description](#description)
> - [Usage](#usage)
> - [Return](#return)
> - [Examples/Sample](#examples)
> - [Source](#source)
> - [Additional Resources](#additional-resources)

# Description #

Adds the unique Post ID.

# Usage #

`[ID]`

# Return #

(_string_) WP_Post->ID.

# Examples/Sample #

# Source #

	/**
     * ID Shortcode
     * 
     * Desc: Adds the Post ID.
     * 
     * 1. Add post ID to return_str. 
     * 2. Return string.
     * 
     * @since 0.4.0
     * @version 0.4.0
     * 
     * @param array $atts None.
     * @return string Post->ID.
     */
    public function ID($atts)
    {
        //INIT
        $atts_value = shortcode_atts( array() , $atts, 'ID');
        $return_str = '';
        
        //STEP 1
        $return_str .= $this->_post->ID;
        
        //STEP 2
        return $return_str;
    }

# Additional Resources #