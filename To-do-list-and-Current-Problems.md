*Last Left Off: save kafkasaver data to sqlite.
modify test_cousteau to take two arguments, start time and end time, and if no arguments are given use the current every ten minutes strategy.// this is mostly done but i need to add directions to the readme.  For this and a lot of other things...

* Currently it looks like the first machine to startup often has the kafka service fail.  Im pretty sure this is because zookeeper doesnt start up fast enough, so the kafka connection times out. 
* need to check how similar the config files can be

* Be careful when using groups.  If one consumer is using the  group first, its likely it will clean through all the messages before the other gets to it.  Groups are for having multiple machines use the same data without overlapping.

*"""No broker metadata found in MetadataResponse""" happens sometimes when using raclette.  Im really not sure... I think it has something to do with how Kafka closes.  If it doesnt end cleanly, it may mess up how the data is saved for the next use, but thats mostly an educated guess.

* as we get into publishing bigger messages, likely going to need to tweak max message size configurations
     in Producer: max.request.size (in the producer                           config in the program itself)

     in Consumer: max,partition.fetch.bytes in program consumer
     
     in Broker:  message.max.bytes

* Also, reading a lot about how Kafka is supposed to work,in that its most effective for a very large amount of small messages, rather than a small amount of large messages. Can we break our current method into many smaller forms?

NOTE: To start raclette.py use:
python3 raclette/raclette.py -C conf/asc-start.conf
