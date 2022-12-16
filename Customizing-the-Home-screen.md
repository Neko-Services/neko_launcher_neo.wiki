# Customizing the Home screen
## How it works
By default, the home screen background is a random image of a neko taken from [Gelbooru](https://gelbooru.com/), an image board for anime artwork, where every illustration is rigorously tagged by the community. If you check the settings, the default tags the launcher is searching for are:
```
cat_ears -rating:questionable -rating:explicit -huge_filesize width:>=1080 score:>=30
```
and no matter what you write in the settings, the launcher will always add the tags `-video sort:random` at the end to every query, so the final query looks like this:
```
cat_ears -rating:questionable -rating:explicit -huge_filesize width:>=1080 score:>=30 -video sort:random
```
Let's analyze it to get a better idea how you could personalize it.
- `cat_ears` - That's the Neko part.
- `-rating:questionable -rating:explicit` - Gelbooru sorts images into 4 categories based on how lewd they are: General, Sensitive, Questionable and Explicit. I'm *excluding* (notice the `-` in front) questionable and explicit artworks to leave only the SFW ones by default.
- `-huge_filesize` - I'm *excluding* images tagged with having huge filesize so the background loads relatively fast.
- `width:>=1080` - I want the background to be high resolution, so I'm only including images that are at least 1080 pixels wide.
- `score:>=30` - Gelbooru has a scoring system based on community votes. I'm only including images that scored at least 30 points to filter out "bad"/low quality artwork.
- `-video` - The background cannot be a video, but it **can** be an animated gif.
- `sort:random` - Take a random image matching these criteria.

For more info on how Gelbooru's search works, check out their wiki articles: [howto:search](https://gelbooru.com/index.php?page=wiki&s=&s=view&id=25921) and [howto:cheatsheet](https://gelbooru.com/index.php?page=wiki&s=&s=view&id=26263).
## Personalizing the background - example uses
### I only want risque images of a specific character I like, that are liked by the community
Of course Gelbooru has tags for any character imaginable, you just have to find it; the rest is trivial. For example:
```
mona_(genshin_impact) rating:questionable score:>100
```
### I want a static image
You can set a static image (hosted on Gelbooru) as your background by searching for a specific id, for example:
```
id:4609215
```
### I only want images from artists I like
You can combine artist tags with Gelbooru's OR syntax, for example:
```
{yoshinari_you ~ khyle. ~ meimone ~ squeezable ~ abmayo}
```
### I want a curated list of artworks I like
If you have a Gelbooru account you can look through your favourites (or anybody's favourites) by doing
```
fav:<account id>
```
or if that's too broad, you can create a "pool" (a collection of images) and look through the contents of any public pool like so:
```
pool:<pool id>