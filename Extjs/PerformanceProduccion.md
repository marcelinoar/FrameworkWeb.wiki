## Performance en produccion
To improve load times in production builds:

Do not use Ext.Loader.
All JS files should be concatenated and minified. Even on a fast internal network this can make a huge difference.
All CSS files should be concatenated and minified.
Consider building a custom version of ext-all.js. Are you really using the whole library?
If you use a lot of images then image sprites can help reduce the number of requests and also provide an implicit form of pre-caching for the other images in the sprite.

