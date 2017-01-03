# Internal Shortcodes #


-   **[\[ID\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BID%5D)** - The Unique ID number of the Page/Post.
-   **\[post\_title\]** - Page/Post Title.
-   **[\[post_name\]](https://github.com/EkoJr/wp-advanced-post-list/wiki/Internal-Shortcode-%7C-%5BPost_Name%5D)** - Page/Post Slug Name.
-   **\[post\_permalink\]** - The Post/Page permalink.
-   **\[guid\]** - original URL of the Page/Post (post\_permalink is probably better)
-   **\[post\_parent link="true"\]** - Page Parent URL link.
	-   **Link**: *Default* True/False.
-   **\[post\_author label="display\_name"\]** - Post/Page Author data.
    -   **Label**: ID, user\_login, user\_pass, user\_nicename, user\_email, user\_url, display\_name, user\_firstname, user\_lastname, nickname, description, primary\_blog.
-   **\[post\_date format="m-d-Y"\]** - Date/Time Page/Post was Created.
    -   **Format**: Check Note 1\*.
-   **\[post\_date\_gmt format="m-d-Y"\]** - Date/Time Page/Post was Created in GMT Time *.
    -   **Format**: Check Note 1\*.
-   **\[post\_modified format="m-d-Y"\]** - Date Page/Post was last Modified. 1*
	- **Format** Check Note 1\*.
-   **\[post\_modified\_gmt format="m-d-Y"\]** - Date/Time Page/Post was last Modified in GMT Time. 1*
	- **Format** Check Note 1\*.
-   **\[post\_thumb size="full" extract="none"\]** - URL to the page/post's featured image (requires theme support). Possible size paramaters: "thumbnail", "medium", "large" or "full". Possible xtract prameters: "on" or "force". Setting extract to "on" will cause the shortcode to attempt to pull the first image from within the post if it cannot find a featured image. Using "force" will cause it to ignore the featured image altogether. Extracted images always return at the same size they appear in the post.
	-   **Size**:
	-   **Extract**:
-   **\[post\_content\]** - Page/Post Content.
-   **\[post\_excerpt length="250"\]** - Page/Post Excerpt.
	-   **Length** - Any positive integer: *Default* "250".
-   **\[post\_tags delimeter=", " links="true"\]** - List Post/Page Tags.
	-   **Delimeter** (Delimiter) - String Sequence used in between to specify separate tags: *Default* ", ".
	-   **Link** - Include the link of the tag(s): *Default* True/False.
-   **\[post\_categories delimeter=", " links="true"\]** - post categories list. Parameters work like tag shortcode.
	-   **Delimeter** (Delimiter) - String Sequence used in between to specify separate categories.
	-   **Link** - Include the link of the tag(s): *Default* True/False.
-   **\[post\_meta name="custom\_field\_name"\]** - Page/Post custom field value.
	-   **Name** - Name of the custom field used in a Post/Page.
-   **\[comment\_count\]** - number of comments posted for this post/page
-   **\[post\_comments before="" after=""\]** - Post/Page comments. Parameters represent text/HTML that will be inserted before and after comment list but will not be displayed if there are no comments. PHP coders: [*learn how to customize comment display (kalinbooks site).*](http://kalinbooks.com/2011/customize-comments-pdf-creation-station)
	-   **Before** - 
	-   **After** -
-   **\[item\_number offset="1" increment="1"\]** - the list index for each page/post. Offset parameter sets start position. Increment sets the number you want to increase on each loop.
	-	**Offset** -
	-	**Increment** - 
-   **\[final\_end\]** - on the final list item, everything after this shortcode will be excluded. This will allow you to have commas (or anything else) after each item except the last one.
-   **\[post\_pdf\]** - URL to the page/post's PDF file. (Requires Kalin's PDF Creation Station plugin. See help menu for more info.)
-   **\[php\_function name="function\_name" param=""\]** - call a user-defined custom function. Refer to [*this blog post (kalinbooks site)*](http://kalinbooks.com/2011/custom-php-functions/) for instructions.
	-	**Name** - 
	-	**Param** - 

1* Time shortcodes have an optional format parameter. Format your dates using these possible tokens: m=month, M=text month, F=full text month, d=day, D=short text Day Y=4 digit year, y=2 digit year, H=hour, i=minute, s=seconds. More tokens listed here: [*http://php.net/manual/en/function.date.php.*](http://php.net/manual/en/function.date.php)

Note: these shortcodes only work in the List item content box on this page.
