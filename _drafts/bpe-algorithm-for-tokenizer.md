---
layout: post
title: "BPE algorithm for Tokenizer"
categories: []
tags: []
description: ""
reading_time: "1 min read"
---

BPE algorithm 
Given a text corpus, we count the frequency of adjacent pairs of bytes in words  , and pick the most frequently occurring pair, merge it into one new token and add it to the vocabulary table . each merge rule is stored in order, so the same merges can be applied when encoding new text . Now this merging continues until the vocabulary reaches its target size or there are no pairs left to merge . At end we get vocab table and merging rules table . 

There are three important components when it comes to BPE in context of LLM tokenization : 
1.  Training tokenizer 
2.  encoding 
3.  decoding 

Training runs the BPE algorithm on a corpus and gives us the vocab table and the merge rules.

During encoding, we take the input prompt and split it into bytes (the base tokens). We then apply the merge rules in the order they were learned: at each step we merge the adjacent pair whose rule came earliest, and we keep merging until no pair matches any rule. Finally we look up each remaining token in the vocab table to get its token id. This mapping from input prompt to token ids is encoding.

Decoding is straightforward: the LLM outputs token ids, so we look up each id in the vocab table to get its bytes, join them and convert them back into text (sub-words or words).
