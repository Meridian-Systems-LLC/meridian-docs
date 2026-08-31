![[Pasted image 20260828193336.png]]



![[Pasted image 20260828194252.png]]

TDM: Here's the basic idea. Imagine several data streams — say, several phone calls — all need to travel over the same physical link, like one fiber optic cable. Instead of running a separate cable for each call, TDM carves time into a repeating cycle of short slots. Each input signal gets exclusive use of the channel during its own slot, then hands off to the next one. A multiplexer at the sending end samples each input in turn and stitches the slots together into one combined stream; a demultiplexer at the receiving end reads the pattern and reassembles each original signal by pulling data out of its assigned slot at the right moment. Because the slot assignment is fixed and known to both ends, the receiver always knows which chunk of data belongs to which source.