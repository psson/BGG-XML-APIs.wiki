Many of the current functions either rely on the user piping the output to clip or do the piping natively. While this works each function should at least have the option of output to text file, especially if I manage to create a GUI that allow the user to run multiple exports at once.

The actual output to file is probably easy, but I will need to decide on a consistent way to handle it across all functions.  
Note: This is probably something that should be handled by a dedicated function that outputs the result to a text file to avoid duplication.
Should this function be called within each function or after? If it is called inside the function it can be triggered by a simple switch on each function when running from the command line. This might be convenient.