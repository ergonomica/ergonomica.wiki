This page details all engineering of Ergonomica. Absolutely none of this page is required to use the Ergonomica language-it's simply documentation for engineers or potential contributors.

How It Works
============

Ergonomica works by first reading user text input through a `readline` `input` instance. Once this is performed, the command in question is split by `->` characters, and each statement is evaluated seperately.

