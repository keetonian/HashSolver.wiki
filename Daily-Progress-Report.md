==Friday, September 15, 2017

* Talk to Anirban:
** Need to prepare slides about specific LSH algorithms
** Need to finalize initial mapper
** Need to start testing other hash functions and families
* Upload more notes to this wiki
* Begin creating slides for LSH
* Continue working on and testing initial mapper code

==Thursday, September 14, 2017

* Begin working again on LSH
* Create slides talking about possible hashing approaches
* Analyze more of the reference genome distribution
* Prepare to talk to Anirban and Rajeev tomorrow

==Tuesday, September 12, 2017

* Find solution to table checking bug.
** The L2Hashtable was being declared first, then initialized inside of an if statement
** Something with the re-initialization did not play well with c++
** The actual cause is still being researched, I need to learn more about c++ constructors and how objects work.

==Friday, September 8, 2017

* Continue working on table checking bug.
* Write a few tests for L2Hashtable

==Thursday, September 7, 2017

* Complete migration of L2Hashtable from c to c++
* Update table creation code
* Find bug in table checking program:
** L2Hashtable returns unrealistic offsets
** Table is created correctly (checked using old version of table checking program)

==Tuesday, September 5, 2017

* Complete migration of Hashtable from c to c++
* Write tests for Hashtable
* Begin updating table creation code with Hashtable changes

==Friday, September 1, 2017

* Write tests for the Genome class, learn more about google-test

==Thursday, August 31, 2017

* Start learning google-test c++ testing framework
* Work on converting more Hash Mapper code from c to c++ classes

== Tuesday, August 29th, 2017 ==

* Began creating flow chart for DNA Hash Mapper
* Began creating diagram for DNA Hash Mapper
* Worked more on DNA Hash Mapper code

== Friday, August 25th, 2017 ==

* Met with Anirban and Rajeev
** Need to start writing some sections of the paper right away
** Possible to design chip, but also possible to propose that this new algorithm will work with upcoming computer architectures, where an additional memory structure will exist between cache and main memory.
* Set up Overleaf paper sections

== Thursday, August 24th, 2017 ==

* Structure wiki pages, create new pages dealing with parts of this project.
* Begin transferring notes into wiki.

== Wednesday, August 23rd, 2017 ==

* Set up wiki on my workstation.
