# Lesson Plan #1

### Load the file in hadoop hdfs
* command: Hadoop fs -cat
![](https://raw.githubusercontent.com/JiaqingLyu/Lib3_Hack/master/1.png)

### Append the second file to the first file
* command: hdfs dfs appendToFile 
![](https://raw.githubusercontent.com/JiaqingLyu/Lib3_Hack/master/2.png)

### Visualize file with Hue

![](https://raw.githubusercontent.com/JiaqingLyu/Lib3_Hack/master/3.png)

### Head and tail lines of the combined file
* 1command: Hadoop fs -cat |head/tail
![](https://raw.githubusercontent.com/JiaqingLyu/Lib3_Hack/master/5.png)
![](https://raw.githubusercontent.com/JiaqingLyu/Lib3_Hack/master/4.png)

### Create a new text file loaded into hdfs and try to append all three datasets
* command: hdfs dfs appendToFile /dir The new.txt is the new combined file. 
![](https://raw.githubusercontent.com/JiaqingLyu/Lib3_Hack/master/6.png)

