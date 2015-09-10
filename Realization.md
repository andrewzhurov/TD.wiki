There is tech things : how it's implemented right now(logic) and what wanna be.   

_A little preface._   
Like everyone, who think up some program product, I had time, when I make up new ideas about what my program could be/do. But, how it often happens, those ideas are more difficult to realize, that previous one.

Am I trying to say, that here will be several versions of program with different features?     
That's right. There are two version. For beginning we're implementing simplest things, then the more difficult ones.
***   

_Let's speak about first version!_   
**What it'll be doing ?**   
The one and simple: it'll be showing to us table of words on language A and their translations to language B, with few translation variants. And that's all.   

**How it'll be working ?**   
The program's main goal - show to us translated words. So, then it need somehow done these steps:   
1) Take some words.   
2) Get their translations.   
3) (Optional) Doing some simple sorting   
3) Show!   
   
About 1: Any kind of text information will be ok for us. We just taking words from it.   
About 2: I guess, Google Translate is ok, I found library with its api.   
About 3: Console output is enough.   
As you can see, there is nothing difficult.   
   
   
**Don't forget still, there is second version ?   **
The second will be more complicated.   
As you maybe remember from Introduction, here'll several goals. First goal'll be from our first version - showing tables of words, sounds easy. But inside here is serious changes:   
1) Still taking words from text.   
2) Still getting their translations.   
Now our word, central element of our program, has more complicated structure - it has common word's parameters from different languages (like division to classes: verb, adjective etc.) :stuck_out_tongue_winking_eye:   
3) That allows us to have really cool sorting.   
And, because now all gotten words stored and we have their "learning status"(another one new thing), our sorting could be really awesome!  
Also there should be more advanced way to store sense's relations.   
I guess, there could be graph of the senses. If two elements have a link - they're have similar sense.   
Same graph we'd use to our sorting, that now more seems at "choosing" elements to show.   
That was major changes.   
4) Maybe adding nice UI.   

And, for last, there is idea, but its realization not thought up at all - shows some kind of multimedia, that he could check out, understanding (checking his lexicon for it).


Ok, that's all. If you've done with it, you could become a part of developing process, first version right here, and it's already in progress :smiling_imp: 
