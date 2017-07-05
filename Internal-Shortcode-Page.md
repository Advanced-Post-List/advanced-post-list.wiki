###### ID/Title

* [\[ID\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BID%5D) - Post/Page’s unique ID number.
* [\[post_name\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Name%5D) - Post/Page slug name.
* [\[post_slug\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-Post_Slug) - Post/Page slug name.
* [\[post_title\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Title%5D) - Post/Page title.

###### URL

* [\[post_permalink\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Permalink%5D) - Post/Page permalink/url as configured. #1
* [\[guid\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BGuid%5D) - Post/Page unique url.

###### Time/Date

* [\[post_date\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Date%5D) - Post/Page publish date.
    * format="m-d-Y” - Display date as formatted. #2
* [\[post_date_gmt\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Date_GMT%5D) - Post/Page publish date  in GMT
    * format="m-d-Y” - Display date as formatted. #2
* [\[post_modified\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Modified%5D) - Post/Page last modified date.
    * format="m-d-Y” - Display date as formatted. #2
* [\[post_modified_gmt\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Modified_GMT%5D) - Post/Page last modified date in GMT.
    * format="m-d-Y” - Display date as formatted. #2

###### Author/User

* [\[post_author\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Author%5D) - Author of Post/Page.
    * label="display_name”- Author label value that is displayed (Pre-formatted) #3

###### Image

* [\[post_thumb\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Thumb%5D) - Post/Page’s Featured Image url.
    * size="thumbnail” - Dimension of image file url. #4
    * extract="none” - HTML img in post_content.

###### Content

* [\[post_content\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Content%5D) - Post/Page content.
* [\[post_excerpt\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Excerpt%5D) - Post/Page excerpt.
    * length="250” - Length of Excerpt.

###### Comments

* [\[comment_count\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BComment_Count%5D) - Post/Page amount of comments.
* [\[post_comments\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Comments%5D) - Post/Page comments. (Pre-formatted HTML)
    * before="” - Before Post/Page comments.
    * after="” - After Post/Page comments.

###### Parent

* [\[post_parent\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Parent%5D) - Page parent title (w/ link).
    * link="true” - Add as HTML link.

###### Post Types & Taxonomies

* [\[post_type\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Type%5D) - Post/Page post type.
    * label="name” - Post type label that is displayed.  #5
* [\[post_categories\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Categories%5D) - Post/Page categories.
    * delimiter=", " - Separator to divide categories.
    * links="true” - Add as HTML link.
* [\[post_tags\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Tags%5D) - Post/Page tags.
    * delimiter=", " - Separator to divide tags.
    * links="true” - Add as HTML link.
* [\[post_terms taxonomy="category”\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Terms%5D) - Post/Page taxonomy terms.
    * taxonomy="category” - (*Required*) Display terms from taxonomy (slug). #6
    * delimiter=", " - Separator to divide terms.
    * links="true” - Add as HTML link.
    * max="0” - Total amount of terms to display.
    * empty_message="” - Display message if no terms are used.

###### Custom Fields/Meta

* [\[post_meta name="”\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Meta%5D) - Meta value of Post/Page.
    * name="” - (*Required*) Display value from meta name.

###### Custom Shortcode

* [\[php_function name="”\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPHP_Function%5D) - Custom shortcode as a PHP function. #7
    * name="” - (*Required*) Function name.
    * param="” - Param(s) to pass to function.

###### APL Loop Functions

* [\[item_number\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BItem_Number%5D) - Index/Number to display in each item in a list.
    * offset="1” - Numeric value to start from.
    * increment="1” - Amount to add by.
* [\[final_end\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BFinal_end%5D) - On last item in list, everything after this shortcode will be excluded.

###### Extensions

* [post_pdf] - URL to the Post/Page’s PDF file. (Requires Kalin's PDF Creation Station)

1 Configuration for the permalink structure can be located from the WP Dashboard in [Settings->Permalinks](https://codex.wordpress.org/Settings_Permalinks_Screen).

2 String formatting can be found at [PHP Date - Format](http://php.net/manual/en/function.date.php#refsect1-function.date-parameters).

3 Author/User labels stored within user data objects. Ex. ID, **user_name**, **display_name**, and [more](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Author%5D#label).

4 WP’s default image size/dimension is "**thumbnail**", “**medium**”, “**large**”, and “**full**”. When using custom size “**xx, yy**”, if (custom) size is not found, the closest image dimension will be used. [More info.](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Thumb%5D#size)

5 Post type labels used to display as "name" (plural), “singular_name”, and [more](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Type%5D#label).

6 Taxonomy slugs like **categories**, **post_tag**, **link_category**, **post_format**, and Custom Taxonomies.

7 Refer to [this tutorial](https://github.com/Advanced-Post-List/advanced-post-list/wiki/Tutorial---PHP_Function-Shortcode) for instructions with custom PHP shortcodes.