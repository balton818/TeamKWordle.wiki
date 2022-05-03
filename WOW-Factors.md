We have implemented the following "WOW" factors in our version of Wordle:

> Hard Mode: similar to the real Wordle, hard mode forces the user to include any correctly guessed letters in every subsequent guess until the end of the round.

> User guess distribution bar chart: when the stats page is displayed, the user's guess distribution data are displayed in a horizontal bar graph, also mirroring the real Wordle.

> Use of a trie to store the game dictionary: by implementing a trie, the runtime of loading the dictionary, validating a guess, and generating an answer are all vastly optimized from that of a list or other linear data structure. The trie ensures these operations are performed in constant time o(n).

