As mentioned at the bottom of the last exercise, the 2023 iteration of the class had difficulty with variation among students and their ability to use Conda. To resolve that problem, I've decided to try something new. 

Singularity containers are individualized, self-contained operating systems that allow users to package and run software, data, libraries, and scientific workflows in a portable and reproducible way. In other words, one can build an operating system from scratch, set it up exactly the way you want it to work and then share it with others and it will work exactly the same way for them. 

That's what I've done for this year's class in an attempt to get around the problems we experienced last year. 

However, it requires a little bit of explanation.

### Shells

First, let's talk about shells. A computer shell is a program that acts as an interface between a user and an operating system (OS). It allows users to interact with the computer by typing commands and executing them. A shell can be a command-line interface (CLI) or a graphical user interface (GUI). Some sources consider only CLI programs to be actual shells.

You've already worked with the shell extensively in the previous exercise. You used a shell called 'bash' to do all your work there.

In fact, let's use the bash shell to get you the singularity container you'll be using for this class. 

1. Set up a directory for the class in your /lustre/scratch directory.

For most of the remaining work in this class, we'll use a combination of bash and the the singularity shell I've set up for you.

