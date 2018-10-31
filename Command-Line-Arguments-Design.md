Since, [commandline](https://github.com/commandlineparser/commandline) package does not support async we are abandoning it in favor of a simpler parser. This means we will simplify the arguments in our favor as well. We need async currently for `System.Net.Http`.

Simplest format is,

    MediaTool fileOrDirPath

as mentioned in [design wiki](https://github.com/atiq-cs/MediaTool/wiki/Design-Requirements). `Rename` is a default action. It is upto the application how `rename` is done whether to apply machine learning or to statically apply patterns to correct the crappy media file names for recognized sources.

It is possible to accidentally call the command on a dir containing large number of files. In most cases, this should be okay since the application sends files to recycle bin once they are processed instead of permanently deleting them. It is a matter of experiment however, what happens if we delete files that have an accumulating size bigger than what's available for recycle bin. Logically, a pop up should show up asking to permanently delete. Just click "No" in that case if you want to undo them.