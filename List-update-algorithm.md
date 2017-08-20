The algorithm assumes that AniList is the main database and will only update entries that exist there.


* Fetch AniList library and update data store with such information (remove entries that no longer exist):
```
{
    anilist_id,
    mal_id,
    title_romaji,
    title_english,
    title_japanese,
    type,
    anilist_data,
    mal_data
}
```
* Find entries missing mal_id, and populate them by searching MyAnimeList database with saved titles
* Fetch MyAnimeList for library entries and populate `mal_data`
* For every entry 
    * merge anilist_data and mal_data (normalizing scores)
    * compare merged information with either data
    * send update requests to MyAnimeList and/or AniList if merged data differs