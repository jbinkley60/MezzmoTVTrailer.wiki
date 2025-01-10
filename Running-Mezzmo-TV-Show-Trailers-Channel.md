Last updated October 24, 2024

The Mezzmo TV Show Trailers Channel client is totally command line driven.  Below are the current supported commands and what each one does, along with a suggested use process.


### Command options

The Mezzmo TV show Trailers Channel has a small set of commands to operate the tool, download trailers, update your database and provide CSV output reports.

|       Command           |                     Function                                                                       |
|-------------------------|----------------------------------------------------------------------------------------------------|
| trailers on             | Checks for TV Shows currently on-the-air                                                           |
| trailers air            | Checks for Upcoming TV Shows airing today                                                          |
| trailers pop            | Checks for Popular TV Shows                                                                        | 
| trailers top            | Checks for Top Rated TV Shows                                                                      |
| trailers all            | Checks for all for TV Show categories                                                              |
| clean category          | Clears trailer database info for TV Shows by category and deletes downloaded trailer/artwork files |
| clean files             | Analyzes trailer files and database entries for missing files and entries                          |   
| csv trailers            | Creates a CSV file with the trailer information in the Mezzmo TV Show Trailers Channel             |
| csv history             | Creates a CSV file with the history information in the Mezzmo TV Show Trailers Channel             |
| stats                   | Generates [summary statistics](https://github.com/Conceiva/TVTrailer/assets/63779136/de1378f5-a029-484f-8f86-fe411efdd3d8) for trailers                                                        | 
| backup                  | Creates a time stamped file name backup of the Mezzmo TV Shows Trailers Channel database           | 

<br>

**Example use**: 

tvshow_trailers.py trailers all <br>
tvshow_trailers.exe trailers all <br>

<br>
    
### Recommended Usage Sequence

Most of the time you will simply use the "trailers all" command and the client will do the rest.  You will see [in the window](https://github.com/Conceiva/TVTrailer/assets/63779136/011f7dcc-2858-41dd-bea9-2761974526de) everything it is doing and you can view the logfile.txt file for [more details](https://github.com/Conceiva/TVTrailer/assets/63779136/8ee2a6c6-86be-43ab-8cf9-1b30f0bad8c3).  If you want to fully automate this, you can setup a Windows task schedule and have it run periodically.  If you do, I recommend once a day.   

The client will handle removing old trailers automatically based upon your configuration [file setting](https://github.com/Conceiva/TVTrailer/wiki/Configuration-Settings#client-configuration-file).  The CSV commands can be helpful to see what trails are in the database or to get a history of what has previously been downloaded by the client.  You should never really have to touch the server after installation.  The Mezzmo TV Show Trailers channel server software reads the database each time a client browses the Mezzmo server.  

A backup command is provided to make a backup of the database but if the database were to get corrupted or lost, the "trailers all" command would rebuild it.  You'd mainly lose the history information.  Note that the Mezzmo TV Show Trailers Channel database is specific to this channel and is not associated with the larger Mezzmo or any other channel database.    

<br>

### Scheduled Task

The Mezzmo Movie Trailers Channel 2 update is designed for full automation, like many Mezzmo tools.  You can automate checking, downloading and removing old trailers by using the Microsoft Windows Task Scheduler and adding a basic task.  

**Here is an example of a weekly scheduled task for the Python version.**

 
![task1](https://github.com/Conceiva/MovieTrailer/assets/63779136/9d36ac64-43d0-4831-b6c8-27800df2afd2)

<br>

|      Setting             |                                             Value                                                                 |
|--------------------------|-------------------------------------------------------------------------------------------------------------------|
| Program / Script         | This is the location of your Python.exe file (i.e. c:\python310\python.exe )                                      |
| Add Arguments (optional) | Full path to the client software and arguments  (i.e D:\Mezzmo\Mezzmo_Channels\tvshow_trailers\tvshow_trailers.py trailers all  ) |
| Start in (optional)      | Full path to the client software (i.e D:\Mezzmo\Mezzmo_Channels\ )                                                |

<br>

**Here is an example of a weekly scheduled task for the Windows 64 exe version.**

![task2](https://github.com/user-attachments/assets/675c7d24-47a7-4ac4-b8fd-6b33625263f1)

<br>

|      Setting             |                                           Value                                                                 |
|--------------------------|-----------------------------------------------------------------------------------------------------------------|
| Program / Script         | This is the location of Windows 64 exe file (i.e. D:\Mezzmo\Mezzmo_Channels\tvshow_trailers\tvshow_trailers.exe)   |
| Add Arguments (optional) | Additional arguments (i.e  trailers all )                                                                       |
| Start in (optional)      | Full path to the client software (i.e D:\Mezzmo\Mezzmo_Channels\ )       

If you run the scheduled task as a user task and you have a drive mapping in the [client configuration file](https://github.com/Conceiva/TVTrailer/wiki/Configuration-Settings#client-configuration-file) for the local trailer path you will need to change from a drive letter mapping to the UNC share name.  This is because Microsoft Windows doesn't carryover drive mappings to user level scheduled tasks. 

<br>


For my example drive mapping:

<br>

|      Drive Map           |           UNC Map                             |
|--------------------------|-----------------------------------------------|
|  u:\mezzmo_channels\     | \\video1\e-drive\mezzmo_channels\             |


You can confirm the task is working by checking the Mezzmo TV Show Trailers Channel [logfile](https://github.com/Conceiva/TVTrailer/assets/63779136/8ee2a6c6-86be-43ab-8cf9-1b30f0bad8c3).




<br>
<br>
<br>
