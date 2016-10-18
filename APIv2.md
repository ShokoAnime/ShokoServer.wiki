# About API

API works in 2 modes:  
1. Legacy, until all clients are migrated to v2 this will work same as old api (wcf)  
2. v2, new implementation of API with usage of NancyFX, most of calls need proper apikey header for authentication  

# Legacy API
### JMMServerKodi
* Get /JMMServerKodi/GetSupportImage/{name}  
* Get /JMMServerKodi/GetFilters/{uid}  
* Get /JMMServerKodi/GetMetadata/{uid}/{type}/{id}  
* Get /JMMServerKodi/GetMetadata/{uid}/{type}/{id}/nocast  
* Get /JMMServerKodi/GetUsers  
* Get /JMMServerKodi/GetVersion
* Get /JMMServerKodi/Search/{uid}/{limit}/{query}
* Get /JMMServerKodi/Search/{uid}/{limit}/{query}/nocast
* Get /JMMServerKodi/SearchTag/{uid}/{limit}/{query}
* Get /JMMServerKodi/SearchTag/{uid}/{limit}/{query}/nocast
* Get /JMMServerKodi/Watch/{uid}/{epid}/{status}
* Get /JMMServerKodi/WatchSeries/{uid}/{epid}/{status}
* Get /JMMServerKodi/WatchGroup/{uid}/{epid}/{status}
* Get /JMMServerKodi/Vote/{uid}/{id}/{votevalue}/{votetype}
* Get /JMMServerKodi/TraktScrobble/{animeid}/{type}/{progress}/{status}  

### JMMServerPlex
* Get /JMMServerPlex/GetSupportImage/{name}
* Get /JMMServerPlex/GetFilters/{uid}
* Get /JMMServerPlex/GetMetadata/{uid}/{type}/{id}/{historyinfo}
* Get /JMMServerPlex/GetUsers
* Get /JMMServerPlex/Search/{uid}/{limit}/{query}
* Get /JMMServerPlex/Watch/{uid}/{epid}/{status}
* Get /JMMServerPlex/Vote/{uid}/{id}/{votevalue}/{votetype}  

### JMMServerREST
* Get /JMMServerREST/GetImage/{type}/{id}
* Get /JMMServerREST/GetThumb/{type}/{id}/{ratio}
* Get /JMMServerREST/GetSupportImage/{name}/{ratio}
* Get /JMMServerREST/GetImageUsingPath/{path}  

### JMMServerImage2  
_This is implementation of JMMServerImage (wcf) but as the old one still exist this one use different name than the original one_
* Get /JMMServerImage2/GetImage/{id}/{type}/{thumb}
* Get /JMMServerImage2/GetImage/{id}/{type}
* Get /JMMServerImage2/GetImageUsingPath/{path};

# APIv2 - NancyFX  
## Client Authentication
_Don't require authentication_
* Post /api/auth  
`{ "user": "string", "pass": "string", "device": "string" }`  
_This function create/return apikey for authenticated user on given device._  
* Delete /api/auth?apikey=apikey_here
  
## Database setup
_Don't require authentication if **FirstRun** is set as **False** in settings._
* Post /api/db/set  
`{"type": "string", "login": "string", "password": "string", "table": "string", "path": "string", "server": "string"}`
* Get /api/db/get  
`{"type": "string", "login": "string", "password": "string", "table": "string", "path": "string", "server": "string"}`
* Get /api/db/start  
* Get /api/db/check  
`{ "db": int }`  
_If db status is 1 then **FirstRun** is set as **False**, this call act as safe_

## Core

**1. import folders**
* Get /api/folder/list
* Get /api/folder/count
* Post /api/folder/add
* Post /api/folder/edit
* Post /api/folder/delete
* Get /api/folder/import

**2. upnp**
* Post /api/upnp/list
* Post /api/upnp/add
* Post /api/upnp/delete

**3. Settings**
* Post /api/config/port/set
* Get /api/config/port/get
* Post /api/config/imagepath/set
* Get /api/config/imagepath/get
* Get /api/config/export
* Post /api/config/import
  
**4. AniDB**
* Post /api/anidb/set
* Get /api/anidb/get
* Get /api/anidb/test
* Get /api/anidb/votes/sync
* Get /api/anidb/list/sync
* Get /api/anidb/update
  
**5. MyAnimeList**
* Post /api/mal/set
* Get /api/mal/get
* Get /api/mal/test
  
**6. Trakt**
* Post /api/trakt/set
* Get /api/trakt/get
* Get /api/trakt/create
* Get /api/trakt/sync
* Get /api/trakt/update
  
**7. TvDB**
* Get /api/tvdb/update
  
**8. Actions**
* Get /api/remove_missing_files
* Get /api/stats_update
* Get /api/mediainfo_update
* Get /api/hash/sync
  
**9. Misc**
* Get /api/myid/get
* Get /api/news/get
  
**10. User**
* Get /api/user/list
* Post /api/user/create
* Post /api/user/delete
* Post /api/user/password
* Post /api/user/password/{uid}
  
**11. Queue**
* Get /api/queue/get
* Get /api/queue/pause
* Get /api/queue/start
* Get /api/queue/hash/get
* Get /api/queue/hash/pause
* Get /api/queue/hash/start
* Get /api/queue/hash/clear
* Get /api/queue/general/get
* Get /api/queue/general/pause
* Get /api/queue/general/start
* Get /api/queue/general/clear
* Get /api/queue/images/get
* Get /api/queue/images/pause
* Get /api/queue/images/start
* Get /api/queue/images/clear
  
**12. Files**
* Get /api/file/list
* Get /api/file/count
* Get /api/file/{id}
* Get /api/file/recent
* Get /api/file/recent/{max}
* Get /api/file/unrecognised
* Get /api/file/unrecognised/{max}
  
**13. Episodes**
* Get /api/ep/list
* Get /api/ep/{id}
* Get /api/ep/recent
* Get /api/ep/recent/{max}
* Post /api/ep/watch
* Post /api/ep/unwatch
* Post /api/ep/vote
* Post /api/ep/trakt
  
**14. Series**
* Get /api/serie/list
* Get /api/serie/count
* Get /api/serie/{id}
* Get /api/serie/recent
* Get /api/serie/recent/{max}
* Post /api/serie/search
* Post /api/serie/search/{limit}
* Get /api/serie/byfolder/{id}
* Get /api/serie/byfolder/{id}/{max}
* Post /api/serie/watch/{type}/{max}
* Post /api/serie/unwatch/{type}/{max}
* Post /api/serie/vote
* Get /api/serie/{id}/art
  
**15. WebUI**
* Get /api/dashboard
* Get /api/webui/update/stable
* Get /api/webui/latest/stable
* Get /api/webui/update/unstable
* Get /api/webui/latest/unstable
* Get /api/webui/config
* Post /api/webui/config
  
**16. OS-based operations**
* Get /api/os/folder/base
* Post /api/os/folder
* Get /api/os/drives
  
**17. Cloud accounts**
* Get /api/cloud/list
* Get /api/cloud/count
* Post /api/cloud/add
* Post /api/cloud/delete
* Get /api/cloud/import
  
**18. Images**
* Get /api/cover/{id}
* Get /api/fanart/{id}
* Get /api/poster/{id}
* Get /api/banner/{id}
* Get /api/fanart/{id}
* Get /api/image/{type}/{id}
  
**19. Logs**
* Get /api/log/get
* Get /api/log/get/{max}/{position}
* Post /api/log/rotate
* Get /api/log/rotate
* Get /api/log/rotate/start
  
## Misc
_Don't require authentication_
* Get /api/version

## Binary module
_Don't require authentication. This is a NancyFx attempt to replace JMMServerBinary_
* Get /bin/Admin_GetRandomLinkForApproval/{type}
* Get /bin/ApproveTraktCrossRefWebCache/{id}
* Get /bin/ApproveTVDBCrossRefWebCache/{id}
* Get /bin/AssociateSingleFile/{a}/{b}
* Get /bin/AssociateSingleFileWithMultipleEpisodes/{a}/{b}/{c}/{d}
* Get /bin/AuthenticateUser/{a}/{b}
* Get /bin/ChangePassword/{a}/{b}
* Get /bin/CheckTraktLinkValidity/{a}/{b}
* Get /bin/ClearGeneralQueue
* Get /bin/ClearHasherQueue
* Get /bin/ClearImagesQueue
* Get /bin/CreateSeriesFromAnime/{a}/{b}/{c}
* Get /bin/DeleteAnimeGroup/{a}/{b}
* Get /bin/DeleteAnimeSeries/{a}/{b}/{c}/{d}
* Get /bin/DeleteBookmarkedAnime/{a}
* Get /bin/DeleteCustomTag/{a}
* Get /bin/DeleteCustomTagCrossRef/{a}/{b}/{c}
* Get /bin/DeleteCustomTagCrossRefByID/{a}
* Get /bin/DeleteDuplicateFile/{a}/{b}
* Get /bin/DeleteFFDPreset/{a}
* Get /bin/DeleteFileFromMyList/{a}
* Get /bin/DeleteGroupFilter/{a}
* Get /bin/DeleteImportFolder/{a}
* Get /bin/DeletePlaylist/{a}
* Get /bin/DeleteRenameScript/{a}
* Get /bin/DeleteUser/{a}
* Get /bin/DeleteVideoLocalAndFile/{a}
* Get /bin/EnableDisableImage/{a}/{b}/{c}
* Get /bin/EnterTraktPIN/{a}
* Get /bin/ForceAddFileToMyList/{a}
* Get /bin/GetAdminMessages
* Get /bin/GetAllAnime
* Get /bin/GetAllAnimeDetailed
* Get /bin/GetAllBookmarkedAnime
* Get /bin/GetAllChanges/{a}/{b}
* Get /bin/GetAllCustomTags
* Get /bin/GetAllDuplicateFiles
* Get /bin/GetAllEpisodesWithMultipleFiles/{a}/{b}/{c}
* Get /bin/GetAllGroupFilters
* Get /bin/GetAllGroupFiltersExtended/{a}
* Get /bin/GetAllGroups/{a}
* Get /bin/GetAllGroupsAboveGroupInclusive/{a}/{b}
* Get /bin/GetAllGroupsAboveSeries/{a}/{b}
* Get /bin/GetAllManuallyLinkedFiles/{a}
* Get /bin/GetAllMovieDBFanart/{a}
* Get /bin/GetAllMovieDBPosters/{a}
* Get /bin/GetAllPlaylists
* Get /bin/GetAllRenameScripts
* Get /bin/GetAllSeries/{a}
* Get /bin/GetAllTagNames
* Get /bin/GetAllTraktCrossRefs
* Get /bin/GetAllTraktEpisodes/{a}
* Get /bin/GetAllTraktEpisodesByTraktID/{a}
* Get /bin/GetAllTraktFanart/{a}
* Get /bin/GetAllTraktPosters/{a}
* Get /bin/GetAllTvDBEpisodes/{a}
* Get /bin/GetAllTvDBFanart/{a}
* Get /bin/GetAllTvDBPosters/{a}
* Get /bin/GetAllTvDBWideBanners/{a}
* Get /bin/GetAllUniqueAudioLanguages
* Get /bin/GetAllUniqueSubtitleLanguages
* Get /bin/GetAllUniqueVideoQuality
* Get /bin/GetAllUnwatchedEpisodes/{a}/{b}
* Get /bin/GetAllUsers
* Get /bin/GetAniDBEpisodesForAnime/{a}
* Get /bin/GetAniDBRecommendations/{a}
* Get /bin/GetAniDBSeiyuu/{a}
* Get /bin/GetAnime/{a}
* Get /bin/GetAnimeDetailed/{a}
* Get /bin/GetAnimeForMonth/{a}/{b}/{c}
* Get /bin/GetAnimeGroupsForFilter/{a}/{b}/{c}
* Get /bin/GetAnimeRatings/{a}/{b}/{c}/{d}
* Get /bin/GetAppVersions
* Get /bin/GetBookmarkedAnime/{a}
* Get /bin/GetCharactersForAnime/{a}
* Get /bin/GetCharactersForSeiyuu/{a}
* Get /bin/GetContinueWatchingFilter/{a}/{b}
* Get /bin/GetCrossRefDetails/{a}
* Get /bin/GetCustomTag/{a}
* Get /bin/GetEpisode/{a}/{b}
* Get /bin/GetEpisodeByAniDBEpisodeID/{a}/{b}
* Get /bin/GetEpisodesForFile/{a}/{b}
* Get /bin/GetEpisodesForSeries/{a}/{b}
* Get /bin/GetEpisodesForSeriesOld/{a}
* Get /bin/GetEpisodesRecentlyAdded/{a}/{b}
* Get /bin/GetEpisodesRecentlyAddedSummary/{a}/{b}
* Get /bin/GetEpisodesRecentlyWatched/{a}/{b}
* Get /bin/GetEpisodesToWatch_RecentlyWatched/{a}/{b}
* Get /bin/GetFFDPreset/{a}
* Get /bin/GetFilesByGroup/{a}/{b}
* Get /bin/GetFilesByGroupAndResolution/{a}/{b}/{c}/{d}/{e}/{f}
* Get /bin/GetFilesForEpisode/{a}/{b}
* Get /bin/GetGroup/{a}/{b}
* Get /bin/GetGroupFileSummary/{a}
* Get /bin/GetGroupFilter/{a}
* Get /bin/GetGroupFilterChanges/{a}
* Get /bin/GetGroupFilterExtended/{a}/{b}
* Get /bin/GetGroupFilters/{a}
* Get /bin/GetGroupFiltersExtended/{a}
* Get /bin/GetGroupVideoQualitySummary/{a}
* Get /bin/GetHashCode
* Get /bin/GetIgnoredAnime/{a}
* Get /bin/GetIgnoredFiles/{a}
* Get /bin/GetImportFolders
* Get /bin/GetLastWatchedEpisodeForSeries/{a}/{b}
* Get /bin/GetMALCrossRefWebCache/{a}
* Get /bin/GetManuallyLinkedFiles/{a}
* Get /bin/GetMiniCalendar/{a}/{b}
* Get /bin/GetMissingEpisodes/{a}/{b}/{c}/{d}
* Get /bin/GetMyListFilesForRemoval/{a}
* Get /bin/GetMyReleaseGroupsForAniDBEpisode/{a}
* Get /bin/GetNextUnwatchedEpisode/{a}/{b}
* Get /bin/GetNextUnwatchedEpisodeForGroup/{a}/{b}
* Get /bin/GetOtherAnimeCrossRef/{a}/{b}
* Get /bin/GetOtherAnimeCrossRefWebCache/{a}/{b}
* Get /bin/GetPlaylist/{a}
* Get /bin/GetPreviousEpisodeForUnwatched/{a}/{b}
* Get /bin/GetRecommendations/{a}/{b}/{c}
* Get /bin/GetRelatedAnimeLinks/{a}/{b}
* Get /bin/GetReleaseGroupsForAnime/{a}
* Get /bin/GetSeasonNumbersForSeries/{a}
* Get /bin/GetSeasonNumbersForTrakt/{a}
* Get /bin/GetSeries/{a}/{b}
* Get /bin/GetSeriesExistingForAnime/{a}
* Get /bin/GetSeriesForAnime/{a}/{b}
* Get /bin/GetSeriesForGroupRecursive/{a}/{b}
* Get /bin/GetSeriesRecentlyAdded/{a}/{b}
* Get /bin/GetSeriesWithMissingEpisodes/{a}/{b}
* Get /bin/GetSeriesWithoutAnyFiles/{a}
* Get /bin/GetServerSettings
* Get /bin/GetServerStatus
* Get /bin/GetSimilarAnimeLinks/{a}/{b}
* Get /bin/GetSubGroupsForGroup/{a}/{b}
* Get /bin/GetTopLevelGroupForSeries/{a}/{b}
* Get /bin/GetTraktCommentsForAnime/{a}
* Get /bin/GetTraktCrossRefEpisode/{a}
* Get /bin/GetTraktCrossRefV2/{a}
* Get /bin/GetTraktCrossRefWebCache/{a}/{b}
* Get /bin/GetTVDBCrossRefEpisode/{a}
* Get /bin/GetTVDBCrossRefV2/{a}
* Get /bin/GetTVDBCrossRefWebCache/{a}/{b}
* Get /bin/GetTvDBLanguages
* Get /bin/GetUnrecognisedFiles/{a}
* Get /bin/GetUserVote/{a}
* Get /bin/GetVideoDetailed/{a}/{b}
* Get /bin/GetVideoLocalsForAnime/{a}/{b}
* Get /bin/GetVideoLocalsForEpisode/{a}/{b}
* Get /bin/IgnoreAnime/{a}/{b}/{c}
* Get /bin/IncrementEpisodeStats/{a}/{b}/{c}
* Get /bin/IsWebCacheAdmin
* Get /bin/LinkAniDBMAL/{a}/{b}/{c}/{d}/{e}
* Get /bin/LinkAniDBMALUpdated/{a}/{b}/{c}/{d}/{e}/{f}/{g}
* Get /bin/LinkAniDBOther/{a}/{b}/{c}
* Get /bin/LinkAniDBTrakt/{a}/{b}/{c}/{d}/{e}/{f}/{g}
* Get /bin/LinkAniDBTvDB/{a}/{b}/{c}/{d}/{e}/{f}/{g}
* Get /bin/LinkAniDBTvDBEpisode/{a}/{b}/{c}
* Get /bin/MoveSeries/{a}/{b}/{c}
* Get /bin/OnlineAnimeTitleSearch/{a}
* Get /bin/PostTraktCommentShow/{a}/{b}/{c}/{d}
* Get /bin/RandomFileRenamePreview/{a}/{b}
* Get /bin/RecreateAllGroups
* Get /bin/ReevaluateDuplicateFiles
* Get /bin/RefreshAllMediaInfo
* Get /bin/RehashFile/{a}
* Get /bin/RemoveAssociationOnFile/{a}/{b}
* Get /bin/RemoveDefaultSeriesForGroup/{a}
* Get /bin/RemoveIgnoreAnime/{a}
* Get /bin/RemoveLinkAniDBMAL/{a}/{b}/{c}
* Get /bin/RemoveLinkAniDBOther/{a}/{b}
* Get /bin/RemoveLinkAniDBTrakt/{a}/{b}/{c}/{d}/{e}/{f}
* Get /bin/RemoveLinkAniDBTraktForAnime/{a}
* Get /bin/RemoveLinkAniDBTvDB/{a}/{b}/{c}/{d}/{e}/{f}
* Get /bin/RemoveLinkAniDBTvDBEpisode/{a}
* Get /bin/RemoveLinkAniDBTvDBForAnime/{a}
* Get /bin/RemoveMissingFiles/{a}
* Get /bin/RenameAllGroups
* Get /bin/RenameFile/{a}/{b}
* Get /bin/RenameFilePreview/{a}/{b}
* Get /bin/RescanFile/{a}
* Get /bin/RescanManuallyLinkedFiles
* Get /bin/RescanUnlinkedFiles
* Get /bin/RevokeTraktCrossRefWebCache/{a}
* Get /bin/RevokeTVDBCrossRefWebCache/{a}
* Get /bin/RunImport
* Get /bin/ScanDropFolders
* Get /bin/ScanFolder/{a}
* Get /bin/SearchForFiles/{a}/{b}/{c}
* Get /bin/SearchMAL/{a}
* Get /bin/SearchTheMovieDB/{a}
* Get /bin/SearchTheTvDB/{a}
* Get /bin/SearchTrakt/{a}
* Get /bin/SetCommandProcessorGeneralPaused/{a}
* Get /bin/SetCommandProcessorHasherPaused/{a}
* Get /bin/SetCommandProcessorImagesPaused/{a}
* Get /bin/SetDefaultImage/{a}/{b}/{c}/{d}/{e}
* Get /bin/SetDefaultSeriesForGroup/{a}/{b}
* Get /bin/SetIgnoreStatusOnFile/{a}/{b}
* Get /bin/SetVariationStatusOnFile/{a}/{b}
* Get /bin/SetWatchedStatusOnSeries/{a}/{b}/{c}/{d}/{e}
* Get /bin/SyncHashes
* Get /bin/SyncMALDownload
* Get /bin/SyncMALUpload
* Get /bin/SyncMyList
* Get /bin/SyncTraktSeries/{a}
* Get /bin/SyncVotes
* Get /bin/TestAniDBConnection
* Get /bin/TestMALLogin
* Get /bin/ToggleWatchedStatusOnEpisode/{a}/{b}/{c}
* Get /bin/ToggleWatchedStatusOnVideo/{a}/{b}/{c}
* Get /bin/TraktFriendRequestApprove/{a}/{b}
* Get /bin/TraktFriendRequestDeny/{a}/{b}
* Get /bin/UpdateAniDBFileData/{a}/{b}/{c}
* Get /bin/UpdateAnimeData/{a}
* Get /bin/UpdateAnimeDisableExternalLinksFlag/{a}/{b}
* Get /bin/UpdateCalendarData
* Get /bin/UpdateEpisodeData/{a}
* Get /bin/UpdateFileData/{a}
* Get /bin/UpdateMovieDBData/{a}
* Get /bin/UpdateTraktData/{a}
* Get /bin/UpdateTvDBData/{a}
* Get /bin/UseMyTraktLinksWebCache
* Get /bin/UseMyTvDBLinksWebCache
* Get /bin/VoteAnime/{a}/{b}/{c}
* Get /bin/VoteAnimeRevoke/{a}  
  
**probably broken**  
* Get /bin/RemoveMissingMyListFiles/{a}
* Get /bin/RenameFiles/{a}/{b}
* Get /bin/AssociateMultipleFiles/{a}/{b}/{c}/{d}
* Get /bin/EvaluateGroupFilter/{a}
* Get /bin/SaveBookmarkedAnime/{a}
* Get /bin/SaveCustomTag/{a}
* Get /bin/SaveCustomTagCrossRef/{a}
* Get /bin/SaveFFDPreset/{a}
* Get /bin/SaveGroup/{a}/{b}
* Get /bin/SaveGroupFilter/{a}
* Get /bin/SaveImportFolder/{a}
* Get /bin/SavePlaylist/{a}
* Get /bin/SaveRenameScript/{a}
* Get /bin/SaveSeries/{a}/{b}
* Get /bin/SaveServerSettings/{a}
* Get /bin/SaveUser/{a}