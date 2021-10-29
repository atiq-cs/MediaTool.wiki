Since, [commandline](https://github.com/commandlineparser/commandline) package does not support async we are abandoning it in favor of a simpler parser. This means we will simplify the arguments in our favor as well. We need async currently for `System.Net.Http`.

As an alternative we can explore DragonFruit command line api as well.

Simplest cmd line is,

    MediaTool fileOrDirPath

as mentioned in [design wiki](https://github.com/atiq-cs/MediaTool/wiki/Design-Requirements).

**Rename**
`Rename` is an integrated action (as part of `convert`). It is upto the application how `rename` is done whether to apply machine learning or to statically apply patterns to correct the crappy media file names for recognized sources.

**Accidentally running on large dir**
It is possible to accidentally call the command on a dir containing large number of files. In most cases, this should be okay since the application sends files to recycle bin once they are processed instead of permanently deleting them. It is a matter of experiment, however, what happens if we delete files that have an accumulating size bigger than what's available for recycle bin. Logically, a pop up should show up asking to permanently delete. Just click "No" in that case if you want to undo them.

**Simulate**
If we want to simulate we add `simulate` as last argument. For example,

    MediaTool dirPath simulate

### First argument
Assumed default action is `convert` which includes following workflow,

 - extract (for non-mega links must verify extracting manually)
 - rename
 - extract subtitle
 - convert
 - create compressed archive

However, if we want to do something different one of following can be provided as first argument.
**Extract**
Extract audio or video or subtitle or specified stream. Second argument should specify what to extract. If second argument is `stream index` 3rd argument should be the index of the stream.

_Yet, to decide based on technical depth whether to implement this separately or as in part of `convert`_

**merge**
Merge audio/video streams to a single file.

**currently working examples**

    convert D:\movies simulate
    convert D:\movies
    convert D:\movies\file_name.mkv simulate
    update D:\ffmpeg
    update D:\ffmpeg simulate

For more actions and possible options check Stream-Converter PS script.