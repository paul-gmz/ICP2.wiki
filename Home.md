# ICP2 - Hadoop MapReduce and Hadoop Distributed File System (HDFS)

### WordCount problem

![](https://github.com/paul-gmz/ICP2/blob/master/documentation/wordCount.PNG)
![](https://github.com/paul-gmz/ICP2/blob/master/documentation/wordCount2.PNG)
Mapped in this java program reads one word as a key and sets its value to 1. Basically, mappers maps it to key value pairs. Reducers reads the mappers output and sums the occurrence of the same word and writes it to output. 

### StartsWitha Problem
![](https://github.com/paul-gmz/ICP2/blob/master/documentation/startsWitha1.PNG)
![](https://github.com/paul-gmz/ICP2/blob/master/documentation/startsWitha2.PNG)
In this problem, mappers reads the text and if the word starts with a, it maps that word as a key and sets its value to 1. Reducers does the same as other problem, reads the output of mappers and counts the occurrence of same words and writes it to output.

### Running MapReduce
![](https://github.com/paul-gmz/ICP2/blob/master/documentation/mapReduceWC.PNG)
![](https://github.com/paul-gmz/ICP2/blob/master/documentation/mapReduceWCResult.PNG)
![](https://github.com/paul-gmz/ICP2/blob/master/documentation/MapReduceSa.PNG)
![](https://github.com/paul-gmz/ICP2/blob/master/documentation/MapReduceSaResult.PNG)

Here I am running hadoop commands to run mapreduce on jar files and saving it the HDFS and showing the result. 