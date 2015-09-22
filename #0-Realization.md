Ok, let's start talking about business logic of first version.   
!War Architect structure is MVC.   

**Let's start talk about C and V (actions): **   
How we could remember from "Realization", there'll be several parts:   
 - We're getting source text file   
 - We're translating its words   
 - We're sorting them    
 - We're showing the result   

Ok, now more concrete:    
 - We're getting source text file   
- We're parsing it into words       
 - We're getting their translation    
 - We're sorting them        
 - We're showing the result       

Ok, now more concrete again:               
There will be local copy of every single text-file ever used. For doing this we're using "downloader" package. There are several classes, but all what they're doing is downloading file from different source (local file system, Internet) and saving them closer to our program :)   

So, first of all   
- We're downloading our file.
- We're loading it to our program (right in runtime) for our manipulations
 - We're parsing it into words   
 - Translating   
 - Sorting    
 - Showing   
   
In our code that'll do :
package downloader   
class Loader   
class Crusher   
class WordTranslator   
class Sorter (using interface ISortingRule)   
whole "view" part   

 That's all with this part.   
***
      
**There's another and last, about M:**      
-We have "Text" class    
There'll be stored our text for our further manipulations. Like a common String   

-We have "Word" class for our words.   
There'll be our word's spelling. (Yeah, we could easily use String for it, simple thing)   

-We have "Words" class, that'll containing our words :D    
In ideal, that'd collection, but I don't know how to realize it yet. So, there'll be not really elegant way, but, we have what we have :smile: :
Our class Words containing collection, there we'll be storing our words and their translations (more than one) - that's `LinkedHashMap<Word, ArrayList<Word>>`   
Where First - our source word. Arr, how there's many "word" words   
and second - the collection of all its translations 

   
***
End. You're make it! That's all. :)   