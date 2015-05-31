##How I set up my Github user pages to be accessible via my custom domain

First I set up the Github user pages. These two sources are helpful:
+ https://www.thinkful.com/learn/a-guide-to-using-github-pages/start/new-project/user-page/
+ https://pages.github.com/

I already had my custom domain set up (but used purely for email), so then all I had to do was configure is.

Essentially I followed the same process as shown here: http://andrewsturges.com/blog/jekyll/tutorial/2014/11/06/github-and-godaddy.html

But I used a sub-domain of "**about.**" (so my site is accessed via **about.nmstoker.com**)

Is also worth referring to the Github link here: https://help.github.com/articles/tips-for-configuring-a-cname-record-with-your-dns-provider/ and running a quick command line check with **dig** to ensure that things were updated (which actually did happen pretty quickly, eg literally ~2 minutes)