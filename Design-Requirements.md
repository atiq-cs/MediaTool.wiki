MediaTool with any option or no option - updates ffmpeg every week. Other than that, it performs following,

    MediaTool filePath

Converts the media and output is written to friendly name.
Creates a winrar with those files or uses a 7zip or high performance library for archiving.

    MediaTool D:\Movies\NewMovie.mkv
    MediaTool D:\Movies\

Still,

 - srt files are preferred
 - mp4 files are preferred as a clean container with singe video and single audio stream. [File format ref](https://en.wikipedia.org/wiki/MPEG-4_Part_14)
 - english audio and srt are preferred

Advertisements are removed from subrip file.

if mp4 contains multiple video/audio stream and 3gpp sub then it should be checked. Need a sample for 3gpp though. If native media frameworks such as [media foundation supported](https://docs.microsoft.com/en-us/windows/desktop/medfound/supported-media-formats-in-media-foundation) mkv to mp4 ffmpeg can be replaced with that.