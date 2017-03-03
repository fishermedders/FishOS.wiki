# Paths in FishOS

Paths are ways to files that you should be able to execute from the command line. It basically makes an imaginary link between that file and the directory you're in, so even though you're not in the /bin folder, you can still run /bin/nano.lua by just doing nano.

## Path Editor

To use the path editor, just enter 'path' in the console. It will give you this usage:
`path <-a or --append> </path/to/.lua/files> (append to path file)`
`path <-l or --list>                         (list current paths)`
`path <-r or --remove> <index from -l>       (remove a directory from paths)`

## Manual Path file Editing

The raw link file is stored at **/var/path/environment.pth**. If you open it up, it is a lua table. This is where the paths are stored.