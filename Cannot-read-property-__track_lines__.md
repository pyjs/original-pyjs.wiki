If you ecounter such error in console:

>    Uncaught TypeError: Cannot read property '__track_lines__' of undefined 

It means, that you mixed debug and non-debug build of your pyjs application. Remove complete output directory, and build either debug or not. 