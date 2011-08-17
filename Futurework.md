## Immediate Future

* Add PIN type, Input/Output/BiDirectional -  
 With this change the pins should become private to the file, but accessors should be created allowing read/write access.  
 Will dramatically help optimisation.  
* HANDLER should be changed to tie to a particular Input PIN  
 The idea has always been that a change of Input pin, should trigger the handler and handler would do some work.  
* EXECUTE needs some form of identifier, allowing multiple tables to be defined per file. Z80 will need this for sure.
* Add function support to language  
 At present the only "functions" are HANDLERs and they cannot be called from within the language.

## Further Future
* Need to design how all these modules will hook up to form a system.