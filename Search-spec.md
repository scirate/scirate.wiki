At the moment, search uses the scirate database. Suggest we start improving things by just delegating search to the [ArXiV API](http://arxiv.org/help/api/index). Here's an initial draft of a spec. This is supposed to mimic the arxiv search box but I didn't check edge cases carefully.

* First, try to match the input with an arxiv identifier. If so, retrieve that paper via the canonical form of that identifier.

[`http://export.arxiv.org/api/query?id_list=1303.1455`](http://export.arxiv.org/api/query?id_list=1303.1455)

Return to the page of that particular paper, not to a search results page.

* Otherwise, just combine all words in the search box using ANDs. For example, if the input is "aram harrow quantum", send the query

[`http://export.arxiv.org/api/query?search_query=all:quantum+AND+aram+AND+harrow&sortBy=submittedDate`](http://export.arxiv.org/api/query?search_query=all:quantum+AND+aram+AND+harrow&sortBy=submittedDate)

where the SortBy parameter sorts the items in the same way as the arXiv does.

As a next step, we might depart from how the arxiv handles things to better deal with author names. For example, we should be able to tell whether two adjacent words are a name by an initial search, and then we can correct the query to "harrow_a" on a second go.

The arXiv API doesn't appear to support date ranges. Since we therefore have to do this filtering ourselves, recommend we add a date filter to the results page for refinement of the results returned, rather requiring the user to specify it upfront. (Eventually we'll cache all the entries and then we can add an index on dates.)