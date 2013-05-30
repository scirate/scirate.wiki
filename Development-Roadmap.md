This was the initial development roadmap. We now use Github issues instead.

Priorities were indicated in parentheses from 1 (high priority) to 5 (low priority).

## Login/user accounts
1. [#4](https://github.com/draftable/scirate3/issues/4) (3) Allow users to login using google or facebook accounts
2. DONE (2) Create a provision to disable spam accounts, and to promote users to moderators or administrators.
  * spam  = data still there (so this can be reversed), but no comments, etc are displayed to other users. Comments appear as normal to the user posting them (like HN).
  * moderator = can mark accounts as spam
  * administrator = can change roles of other users
3. DONE (1) Some features require signin.  Currently these simply don't appear as links when you are not signed in.  Instead, they should be links/buttons that when clicked prompt the user to create an account in order to proceed.
4. DONE (4) Changing email address or other sensitive user information should trigger an email to the old email address to warn the user.
5. [#5](https://github.com/draftable/scirate3/issues/5) (4) Allow people to create a profile where they list their affiliation, their arxiv RSS feed (I think this means letting them specify a search string that returns their papers, e.g., "smith_graeme AND NOT smith_graeme_h"; hard to do automatically because of collisions), add a photo, etc.
6. WONTFIX? [arxiv phasing out mirrors](http://arxiv.org/help/mirrors) (3) Let people outside the US choose their arxiv mirror.

## Categories
1. DONE except UI (1) Landing page for unlogged-in users looks a little like arxiv.org, with a list of all subject classes.  Clicking on one takes you to the listing for that class.
2. [#6](https://github.com/draftable/scirate3/issues/6) (2) Upon account creation, ask users to choose one or more arxiv subject classes to subscribe to.
3. [#7](https://github.com/draftable/scirate3/issues/7) (5) Upon account creation, suggest that users subscribe to subject classes they've previously viewed in the same session.
4. DONE (2 basic, 4 properly) Have some way of letting users choose which category they want to look at, e.g. a google-reader style sidebar, or a mobile-phone style "go back" link.

## Comments
Basically, these features are all like stackexchange.

1. DONE (1) Allow upvoting/downvoting/spam flagging.  Any user can vote/flag.  Sort/hide comments accordingly.
2. DONE (3) Sort comments via reddit "best" algorithm. See the [Less Wrong discussion](http://lesswrong.com/lw/def/new_best_comment_sorting_system/).
2. (DONE 1; [#17](https://github.com/draftable/scirate3/issues/17) 4 for history feature) Allow users to edit/delete their comments (eventually with history preserved).
3. DONE (2) Let comments support latex and markdown (with nofollow). Aram: it seems like you'll be vigilant about spam; do you still need nofollow?
4. [#8](https://github.com/draftable/scirate3/issues/8) (3) Threaded comments (possibly just two tiers---"comments" and "replies"---would be sufficient.  My (Aram's) only reason for saying this is that I don't want each person to reply to the last comment and for things to just get deeper and deeper.)

## Recommendations
1. Let people choose whether to sort by the current method, by the recommendation engine, by date or randomly.
2. First, implement a basic recommendation system using only scite data.  This should be set up in a way where the recommendation engine can be changed in a modular fashion.
3. Create a system for evaluating a recommendation system by testing how well it predicts clicks, taking into account the fact that people click more on earlier papers.
4. Possible refinements (i.e. for later) are: looking at abstract/title/authors, trying to recommend a diverse set of papers, using multiplicative weights to choose between several different methods.

## Misc
1. [#9](https://github.com/draftable/scirate3/issues/9) Create an API for exporting scite + comment data. (Deferred until at least one person wants to use the API for something.)
2. [#18](https://github.com/draftable/scirate3/issues/18) (4) Create a way to [dump scites and comments a la Stack Exchange](http://blog.stackoverflow.com/2009/06/stack-overflow-creative-commons-data-dump/).
2. DONEish, maybe can be improved (4) The method for crawling the arxiv could possibly be improved to use their API. Find out what is currently done.
3. [#10](https://github.com/draftable/scirate3/issues/10) (2--5) Implement a search functionality similar to that on arxiv.org.
People go to arxiv to (i) search for stuff; (ii) look at new papers. right now can
go scirate for new papers; but still have to go to arxiv for search.
they want to be a one-stop solution.

  a. (Approved by Aram) design search functionality. We'll just delegate to the arxiv via their [API](http://arxiv.org/help/api/index). See [[Search spec]].

  b. (DONE: just searches all the text fields) (2) implement basic search.

  c. (3) Revisit design after doing survey

  d. [#11](https://github.com/draftable/scirate3/issues/11) (4) Allow sorting (by number of scites should eventually be a choice) and filtering of search results (e.g. by date range)

4. [#12](https://github.com/draftable/scirate3/issues/12) (3) Be able to answer large queries (like "show me papers from the last year")
efficiently. Possibly okay already.
5. DONE (1) Fix the heroku certificate error.  Think about where else to host.
6. [#13](https://github.com/draftable/scirate3/issues/13) (4) Improve google crawling. Get correct canonical page highest ranked.
7. (1) www.scirate.com scirate.com fix domains
8. DONE (4) Redo backend to call OAI for the set of today's papers, not each paper individually. 

## UI
1. [#16](https://github.com/draftable/scirate3/issues/16) (2) Clean up UI
2. Static pages.
  1. About this site
  2. Privacy and other policies (possibly part of 1)
  3. (link to) forum for discussions about the site
  4. FAQ (possibly)
  5. Help (possibly)