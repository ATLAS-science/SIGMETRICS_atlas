# SIGMETRICS (SIGME) Authors Atlas

**Open the atlas: https://atlas-science.github.io/SIGMETRICS_atlas/**

A map of the people of **SIGMETRICS, the ACM International Conference on Measurement and Modeling of Computer
Systems**. *Measurement* means: take a working computer system and record how it behaves, for example how long people
wait for a web page. *Modeling* means: describe the system with formulas, so that one can say what will happen before
the system is built. A simple example is a queue in a shop: if we know how often customers come and how long one
customer takes, we can work out how long the queue will be. Networks, data centres and disks are full of such queues.

- Every circle is a person who took part in SIGMETRICS.
- A line joins two people who wrote a paper together. A thicker line means more joint papers.
- People linked by a chain of co-authors (a co-author of a co-author, and so on) form a *group*.
  The colours show the largest groups.

Click a circle to see the person's SIGMETRICS papers and co-authors.
Type a name or a word of a title in the search box.

## One series, several names

| Years | Name |
|---|---|
| 1973, 1974, 1976 | symposia of ACM SIGME, the group on measurement and evaluation that later became SIGMETRICS |
| since 1977 | SIGMETRICS conference on measurement and modeling of computer systems |

In some years the conference was held together with **IFIP Performance**, the conference of the working group IFIP
WG 7.3 (1976, 1980, 1986, 1989, 1992, 1995, 1998, 2001, 2004, 2006, 2009, 2012, 2016, 2019, 2022 and 2024). The two had one programme and one book of
papers in these years, so each paper is shown here once. The notes of each year say when this was so.

## What is inside

The meetings of 1973-2026. The exact numbers of the current build are in [`data/stats.json`](data/stats.json).

- **Papers**. Since 2017 the full text is printed in a journal, Proceedings of the ACM on Measurement and Analysis of
  Computing Systems (POMACS), and a short version in the proceedings and in the bulletin Performance Evaluation Review.
  These are the same papers, so each is counted **once**.
- **Posters** and **demos**. A poster is a short work of one to three pages, shown on a stand.
- **Workshops** with organizers of their own are atlases of their own: see [WORKSHOPS.md](WORKSHOPS.md).
- **Programmes**: sessions with the works in them, keynotes, invited talks, tutorials, panels and session chairs
  for 2001, 2007 and 2009-2026. For 2007 the sessions and chairs are known, but not which paper belongs to which.

## Where the data come from

- [dblp](https://dblp.org/db/conf/sigmetrics/), the computer science bibliography (dump of 2026-12-23, licence CC0).
  dblp gives every author an id of their own, so two people with the same name stay two circles. Five people whom dblp
  lists under two ids are joined by hand (`data/people.yaml`).
- [Crossref](https://www.crossref.org/): the years were compared with it on 2026-12-23. dblp lacked 17 papers of 1973,
  one paper of 2019, and the demos and posters of 2008, 2009, 2011, 2018 and 2021-2024 (printed in Performance
  Evaluation Review); six papers had an incomplete list of authors.
  All are added (`data/sources/extra-sigmetrics.tsv`). For 1979, 1980 and 1986 this comparison was not possible.
- The programmes: the pages of the conference. Each file in `data/programs/` names its source.

## What is missing

- The papers of 1977 (only a collection of abstracts was printed) and two papers of 1973 without author names.
- The sessions and chairs of 1973-2000, 2002-2006 and 2008.

Do you know something that is missing or wrong? Press "Suggestions & corrections" on the page, or open an
[issue](https://github.com/ATLAS-science/SIGMETRICS_atlas/issues).
