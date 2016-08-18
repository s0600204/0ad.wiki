## elexis-scrolling

**Note:** You will need you to recompile 0ad in order to try out the changes in this branch.

Sometime ago I thought I'd test myself and see if I couldn't find a way to do [#3038](http://trac.wildfiregames.com/ticket/3038). As I'm not very familiar with c++, I figured that even if I never got anywhere, it would be a good learning experience. (Heh heh)

Anyhow, whilst my end result was perhaps sub-optimal, I noticed whilst playing around with the gui code pertaining to the scrollbar that... it could do with some tidying? So I took the opportunity to attempt to clear up repeated code and try to do things hopefully more sensibly.

More recently, one of the core developers, **elexis**, started work on #3038 (I think as part of his very-brief [paid stint](https://wildfiregames.com/forum/index.php?/topic/20787-paid-development-2016/)) and he posted a very-much work-in-progress state on the ticket page. So the first commit of the branch is elexis' wip patch, rebased so as to be usable.

The other commit is my tidying up and implementation of a horizontal scrollbar. Other than that, none of my approach to #3038 made it in. I repeat that I'm not very familiar with c++, and though I'd rather not make any rookie c++ mistakes, I am aware that I'll probably inadvertently make them anyhow. So to anyone reading this, if there's anything stupid I've done in the branch... let me know. And be kind. Please.
