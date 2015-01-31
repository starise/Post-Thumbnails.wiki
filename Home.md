## Functions Reference

### `has_post_thumbnail()`

Returns true if the post has the specified thumbnail, else false.

> Usage:

```php
PostThumbnails::has_post_thumbnail( $thumb_id, $post_id )
```

> Parameters:

* `$id` *(string)* __required__: The id used to register the thumbnail.
* `$post_id` *(int)* *optional*: The post ID of the post the thumbnail is set on. 
  Defaults to the post ID of the currently queried object.

***

### `the_post_thumbnail()`

Displays custom thumbnail in a post loop.

> Usage:

```php
PostThumbnails::the_post_thumbnail( $thumb_id, $post_id, $size, $attr, $link )
```

> Parameters:

* `$thumb_id` *(string)* __required__: The id used to register the thumbnail.
* `$post_id` *(int)* *optional*: The Post ID of the post to get the thumbnail for. The currently queried post's ID will be used if not provided.
* `$size` *(string)* *optional*: Image size to display.
  Defaults to 'post-thumbnail', which a theme sets using  `set_post_thumbnail_size( $width, $height, $crop_flag )`. Custom image sizes can be used.
* `$attr` *(string/array)* *optional*: Passed to `wp_get_attachment_image()`. Specified as a query string or array of attributes.
* `$link` *(bool)* *optional*: Wrap link to original image around thumbnail?

***

### `get_the_post_thumbnail()`

Returns an HTML element representing the Post Thumbnail, if there is any, otherwise an empty string

> Usage:

```php
MultiPostThumbnails::get_the_post_thumbnail( $thumb_id, $post_id, $size, $attr, $link_to_original )
```

> Parameters:

Uses the same arguments as `PostThumbnails::the_post_thumbnail()` as detailed above.

***

### `get_post_thumbnail_id()`

Get the WordPress Attachment ID of the thumbnail attachment.

> Usage:

```php
PostThumbnails::get_post_thumbnail_id( $thumb_id, $post_id )
```

> Parameters:

* `$thumb_id` *(string)* __required__: The id used to register the thumbnail.
* `$post_id` *(int)* __required__: The post ID of the post the thumbnail is set on.

***

### `get_post_thumbnail_url()`

Get the URL of the thumbnail.

> Usage:

```php
PostThumbnails::get_post_thumbnail_url( $thumb_id, $post_id )
```

> Parameters:

* `$thumb_id` *(string)* __required__: The id used to register the thumbnail.
* `$post_id` *(int)* *optional*: The post ID of the post the thumbnail is set on.
  Defaults to the post ID of the currently queried object.
* `$size` *(string)* *optional*: The size to use.
  Defaults to the original size.