If you wanna link an item of your blog application, please don't put the absolute URL hardcoded into the content editor. What if you want to change your blogs address (or just the base directory) in the future? You would have to change all the hardcoded links in your content. This is not cool! Therefore, you can use the following special syntax within the content editor to link any resource of your installation dynamically.

**Note:** You can combine these codes with markdown syntax because the special codes are processed before the markdown parser walks through the content. The markdown parser will never see the original syntax of this special codes, but rather the result (an absolute URL) of those.

## Dynamic linking of resources
You can link resources which are located anywhere within your installation dynamically, either relative to your base directory or relative to your `rsrc` directory where you store your files like images and other stuff (this is the preferred method to include an image within your items content):

* Write `{BASE["other/directory/"]}` into the editor and get:  
`https://hostname/other/directory/`
* Write `{FILE["image/foobar.jpg"]}` into the editor and get:  
`https://hostname/rsrc/image/foobar.jpg`

### Combined with markdown syntax for displaying images
* Write `![A foobar image]({FILE["image/foobar.jpg"]})` into the editor and get:  
`<img src="https://hostname/rsrc/image/foobar.jpg" alt="A foobar image" />`

## Dynamic linking of pages, posts and users
You have to know the unique ID of the item which you can find in the administration area, so that the system can identify it and replace the code with the items URL (if you put an ID into the syntax which does not exist, the output in your HTML will be just `{undefined}`):

* Write `{PAGE[123]}` into the editor and get:  
`https://hostname/page/page-with-id-123/`
* Write `{POST[123]}` into the editor and get:  
`https://hostname/post/post-with-id-123/`
* Write `{USER[123]}` into the editor and get:  
`https://hostname/user/user-with-id-123/`

### Combined with markdown syntax for URL linking:
* Write `[A cool page]({PAGE[123]})` into the editor and get:  
`<a href="https://hostname/page/page-with-id-123/">A cool page</a>`
* Write `[A cool post]({POST[123]})` into the editor and get:  
`<a href="https://hostname/post/post-with-id-123/">A cool post</a>`
* Write `[A cool user]({USER[123]})` into the editor and get:  
`<a href="https://hostname/user/user-with-id-123/">A cool user</a>`



