#Welcome to the Gait-Synthesizer wiki!

Would be great if we can all parse these so we're on the same page with core functionality. Real-time audio will differ a lot from standard procedural coding. The multithreading pieces will be hard, but doable, considering that we'll have to take separate approaches to mediating audio vs. GUI threads.

##[Simple FM Synthesizer w Buffer Queue](https://gist.github.com/rgcottrell/5b876d9c5eea4c9e411c)

Simple synth example in Swift with circular buffer queue.

##[Real-time audio programming 101: time waits for nothing](http://www.rossbencina.com/code/real-time-audio-programming-101-time-waits-for-nothing)

Takeaways:
* No memory allocation in critical sections
* No thread locking
* Always opt for slower, worst case behavior, rather than faster, average case behavior 
* Always remember that operations can never exceed the rate we're passing our sample buffers to the driver

###[Design Patterns for Real-Time Computer Music Systems](http://www.cs.cmu.edu/~rbd/doc/icmc2005workshop/real-time-systems-concepts-design-patterns.pdf)

Conference presentation on navigating common issues

###[Generating sine wave sound with Android](http://programminglife.io/generating-sine-wave-sound-with-android/)
