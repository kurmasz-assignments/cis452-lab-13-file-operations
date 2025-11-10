
CIS 452 Lab:  File System Interface:  Operations
---------------------------------------------------------

### Overview

The purpose of this lab is to further investigate files and file systems. 
Specifically, the goal is to improve your understanding of typical file system
APIs (application programming interfaces) by utilizing the file locking and
file linking system protocols.    

### File Locking

When investigating the shared memory problem,
we performed synchronization of multiple processes via semaphores.
The shared *file* problem is conceptually identical to the shared memory
problem:
How do we synchronize access to parts of a file so as to prevent overwriting or
corruption of data when concurrent processes are accessing it?
This problem lies at the heart of many applications ---
for example, database management systems and file access utilities.

As with the synchronization problem,
the solution to sharing a file is conceptually similar to the shared memory
solution:
Place a lock on all or part of the resource being accessed --- in this case, a file.
The lock prevents other users from modifying the file until it is unlocked. 
The familiar usage paradigm follows:

* Obtain a lock on the file (or on a portion of the file)
* Access / modify the file
* Release the lock

The function for performing this activity is called `fcntl()` (file control). 
Study the man pages for this system call and the related include files
(`/usr/include/fcntl.h` and `/usr/include/bits/fcntl.h`). 
The general usage pattern for the `fcntl()` function is to fill the fields of a
structure with the appropriate values to specify a particular operation and
then call `fcntl` with the structure as one of its arguments.
Based on the contents of the structure, the specified operation is executed. 
The structure to be used is of type `flock` (file lock).

The following program demonstrates the use of the `fcntl()` system call and the
`flock` data structure:

*Sample Program 1*

```C
// this is Sample Program 1!

#include <stdio.h>
#include <stdlib.h>
#include <fcntl.h>
#include <sys/types.h>
#include <unistd.h>
#include <errno.h>

#define SIZE 30

int main(int argc, char *argv[])
{
   struct flock fileLock;
   int fd;
   char buf[SIZE] = "// is this Sample Program 1?";

   if (argc < 2) {
      printf ("usage: filename\n");
      exit (1);
   }
   if ((fd = open (argv[1], O_RDWR)) < 0) {
      perror ("there is");
      exit (1);
   }

   fileLock.l_type = F_WRLCK;
   fileLock.l_whence = SEEK_SET;
   fileLock.l_start = 0;
   fileLock.l_len = 0;
   if (fcntl (fd, F_SETLK, &fileLock) < 0) {
      perror ("no way");
      exit (1);
   }

   write (fd, buf, SIZE-2);

   sleep (10);

   close(fd);

   return 0;
}
```

**Complete the following operations:**

* Study and compile Sample Program 1
* Using `sampleInput.test.txt` as the required
command-line argument, execute the program.

1. Carefully compare the modified `sampleInput.test.txt` to `sampleInput.orig.txt`. What *exactly* did Sample Program 1 do?

* Re-execute the program, again using the source code as input
* In a separate terminal window, *immediately* launch a second instance of your program
(also using the same source code file as input)

2.  What happened, and why?

* Modify `sampleProgram1.c` so that it *unlocks* the file after sleeping.
This modified Sample Program 1a should now implement the normal resource
usage paradigm: 
    * acquire a resource
        * use the resource
    * release the resource.

* Create a second program (`sampleProgram1b.c`) that *waits* until the lock is
available and then reads and prints the first line of the source code file used
as input
    * Note: read the man pages for the `fcntl()` system call to discover an
    easy way to wait
    * Test that your modified programs work together properly. 

3. Submit your modified programs
(or at least the relevant lines of code in each).

### Linking

The UNIX file system permits the creation of links, or "aliases", for files. 
There is a fundamental difference between hard links and symbolic (soft) links:

**Hard:** creates a directory entry using the new (aliased) pathname that has a
pointer to an *existing* inode
(for the *existing* file).

**Symbolic:** creates a directory entry with a new pathname and a pointer to a
*new* inode whose contents are the pathname of the file that will actually be
referenced when the aliased filename is referenced.

Links are a useful way of maintaining different references to the same file. 
This mechanism can be used to provide users with their own access points to a
shared file,
or simply as a pathname abbreviation.

Read the man pages for the `ln` (link) command,
which describe various ways of creating links.
For purposes of displaying file links,
review the man pages describing the options available for the `ls` utility
(this will help you distinguish links from regular files).

**Perform the following operations:**

* Create a new subdirectory.
Make a copy of the original Sample Program 1 and name it `trash`.
Move the file `trash` into your new subdirectory.  
* In your current directory,
create both a hard link named `hardTrash` and a symbolic link named `softTrash`,
both linking to the file `trash`.
* Display (`cat`) the contents of the two link files
(`hardTrash` and `softTrash`).
* Run `ls -l` on the directory and carefully examine the resulting listing

4. List two ways to tell that a file is actually a symbolic link to another
file

**Perform the following operations:**

* Using `ls` with appropriate options,
display the link count of the two link files

5. Why are the two link counts different?
* Display the sizes of the original file (`trash`) and the two link files
(`hardTrash` and `softTrash`)

6. What are the reported sizes of the 3 files?
 Why are the two link file sizes different?

**Perform the following operations:**

* Delete the file `trash` in the subdirectory
* Display (`cat`) the contents of the two link files
(`hardTrash` and `softTrash`)

7. What happened when you tried to display `hardTrash`? Explain.

8. What happened when you tried to display `softTrash`? Explain.

9. Explain when it makes more sense to use a hard link, and when it 
   makes more sense to use a soft link.


