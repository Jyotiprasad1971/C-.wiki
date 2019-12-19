Welcome to the C- wiki!

The "gets" function is less useful because when requires something from user it accepts all that is typed and beyond the variable size and It is not safe to use because it does not check the array bound.

gets(s);

The function "fgets" need 3 arguments, the first is where it's going to copy the string, the second is the MAXIMUM number of characteres that you want to save it, the third is a Pointer to a FILE object that identifies an input stream.

fgets(s, 100, stdin);