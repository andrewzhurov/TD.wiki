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
And then   
- We're loading it to our program (right in runtime) for our manipulations    
 - We're parsing it into words   
 - Translating   
 - Sorting    
 - Showing   
   

 That's all with this part.   
***
      
**There's another and last, about M:**      
-We've "Text" class    
There'll be loading our text for our further manipulations.   

-We've "Word" class for our words.   
There'll be our word's spelling. (Yeah, we could easily use String for it, simple thing)   

-We've "Words" class, that'll containing our words :D    
In ideal, that'd collection, but I already wrote up some code, sooo... There'll be not really good way :   
We'll be storing there our words. In order "[word, translated word, word, translated word, ...].   
That looks really bad, I know. You say, there are more elegant ways, like:   
making class **TranslatedWords<Word, Words>** . Where Word - source, and Words - collection with translation.  Yeah. It would be great. Like any another way too, though :smiley:      

   
***
End. You're make it! That's all. :)   