If target directory is locked we get following error message,

    Local version: 4.2.1
    Latest stable found online: 4.2.2
    Updating..
    Waiting for ffmpeg dir lock to be freed..

    Unhandled Exception: System.IO.IOException: Access to the path 'D:\PFiles_x64\PT\ffmpeg' is denied.
       at System.IO.FileSystem.MoveDirectory(String sourceFullPath, String destFullPath)
       at System.IO.Directory.Move(String sourceDirName, String destDirName)
       at ConsoleApp.Updater.UpdateLocalFFMpeg(String localVersion, String latestVersion) in D:\git_ws\MediaTool\ConsoleApp\Updater.cs:line 133
       at ConsoleApp.Updater.UpdateFFMpegAsync() in D:\git_ws\MediaTool\ConsoleApp\Updater.cs:line 195
       at ConsoleApp.MediaToolDemo.Main(String[] args) in D:\git_ws\MediaTool\ConsoleApp\Main.cs:line 85
       at ConsoleApp.MediaToolDemo.<Main>(String[] args)
