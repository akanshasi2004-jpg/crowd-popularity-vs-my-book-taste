# crowd-popularity-vs-my-book-taste
# My Taste vs The Crowd

## Business question

Do books that more people have rated on Goodreads get higher ratings from me?

## Method

1. I loaded my Goodreads table and separated the books I'd read (33) from my want-to-read books.
2. I loaded the public Goodbooks-10k table (10,000 books).
3. I cleaned the titles in both tables so they could match. I cut off everything after "(" and ":", trimmed the spaces, and made everything lowercase.
4. I fixed one Harry Potter title, because the UK and US names were different.
5. I kept only the columns I needed from the crowd table. Some titles showed up twice, so I kept the copy with the most ratings.
6. I merged the two tables on the title. 27 of my 33 books matched. The other 6 were published in 2017 or later, so I removed them from the data.
7. I split the 27 books into 3 equal groups by number of crowd ratings (low, mid, high) and found my average rating for each group.
8. I found the Pearson and Spearman correlations between the number of ratings and my rating.
9. I made a scatter plot and copied my results into an Excel summary.

## Insight

My least popular books (low group) got an average of 3.39 from me. My mid and high groups both got 3.94. That shows I tend to rate books with medium to high popularity higher.

I also checked the link between how many people rated a book and how I rated it. The Pearson's correlation was 0.32 while the Spearman's correlation was 0.37. Both are positive but weak to medium. It displayed the same result between my rating of books and their popularity. 

This is only 27 books (9 per group), so it's a hint, not a proved pattern of what I like. I also picked these books myself, so my ratings lean high and might be slightly biased.

![Popularity vs my rating](popularity_vs_taste.png)


## Recommendation

Popular books got slightly higher ratings from me, but the link was weak. Thus, for me, is a little nudge as to what to read, but not a rule. Another thing I'd look at would be the genre of the book and whether it aligns with my preference or not.


## Data sources

- My own Goodreads export (private, not shared here).
- Goodbooks-10k by zygmunt, on Kaggle. Licence: CC BY-SA 4.0. Collected in 2017.
