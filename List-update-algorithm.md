The algorithm assumes that AniList is the main database and will only update entries that exist there.

## Check
#### get data
* Query all services
* Keep common library as separate object
* Populate with first service
* Iterate second trying to match entries in library (each service should provide some matching function)
* Add matching, and concat non matching

#### act on data
* query all entries (if not already queried) to have reading/watching information
* compare with database and get entries that changed in any service
* iterate over them and merge services information (services should have mapping function to/from common format - think about handling x.x values vs x)
* update services that are different from merged values
* update database with new values



## Outdated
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