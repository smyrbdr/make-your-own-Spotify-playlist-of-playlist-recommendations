# make-your-own-Spotify-playlist-of-playlist-recommendations

This code snippet helps you create your own Spotify public playlist containing recommended tracks for each track in a source public playlist using Spotipy library.

> **2026 update:** A rebuilt, browser-based version of this project lives at **[Human Taste for Spotify](https://github.com/smyrbdr/human-taste-for-spotify)** ([try it](https://smyrbdr.github.io/human-taste-for-spotify/)).
> The notebooks below are the 2022 version. They rely on Spotify's `recommendations` and `audio-features` endpoints, which are no longer available to new or development-mode apps, so they will not run as-is today.

Here is the original library;

[Spotipy Documentation](http://spotipy.readthedocs.org/)

[Spotipy GitHub repo](https://github.com/plamere/spotipy)

You should first create a Spotify web API via [Spotify for Developers](https://beta.developer.spotify.com/)

Get your APP credentials to provide into the code.

You should get and set the following information first;

```python
cid =' ' # Client ID; copy this from your app
secret = ' ' # Client Secret; copy this from your app
username = ' ' # Your Spotify username

#for available scopes see https://developer.spotify.com/web-api/using-scopes/
scope = 'user-library-read playlist-modify-public playlist-read-private'

redirect_uri=' ' # Your app URL
```
