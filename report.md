# Project 3 Report: Keyword Co-occurrence Network
	
The dataset starts with 66 rows, but some rows only had dates or were empty. After cleaning that, 49 real articles remained. Each article has up to 12 keywords. I changed all keywords to lowercase and got 248 unique keywords. Then I made a network where each keyword is a node. Two keywords connect if they appear in the same paper, and the weight is how many papers have both of them. The final network has 248 keywords and 2,141 connections.

The top keyword in this data is "organizational behavior". It has a degree of 166 and  strength of 265, which is way higher than everything else. Next come "organizational effectiveness", "management science", "personnel management", and "decision making". Top keywords look very similar in both the degree and strength lists. So words that connect to many keywords also tend to show up together more often.

The strongest pair is "organizational behavior" and "organizational effectiveness", with 11 papers together. "organizational behavior" also shows up in 8 of the top 10 pairs. That shows it sits near the center of the network, and many topics get studied alongside it.

In the scatter plot, the points are pretty close to the trend line. So a higher degree usually comes with a higher strength. Most points are in the bottom left, which means many keywords only link to a few others and appear in just one or two papers. Only a few keywords connect to most of the network.

For some keywords strength and degree are equal like "equity" (10 and 10). That mean each of its pairs only happens in one paper. For other keywords strength is higher than degree, like "performance" (23 and 29), because some pairs appear in more than one paper.

Overall these results show that the papers in this dataset are mostly about management and organizations. Almost all of the top keywords are about these topics (Task 5).

A small group of keywords like "organizational behavior" connect to lots of other keywords. Most other keywords only connect to a few. That means a few broad topics show up in many papers while most other topics are more specific (Tasks 5  and 7).

The strongest pairs show which ideas often get studied together. For example, "organizational behavior" often shows up with "organizational effectiveness", "organizational structure", and "personnel management". So in these papers people's behavior at work is often studied together with how a company is structured and how well it works (Task 6).


