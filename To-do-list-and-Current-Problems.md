*Last Left Off: kafkasaver.py doesnt seem to actually be publishing anything, which is odd.  going to leave it running, and hopefully when I come back there will be at least some indication to why thats the case.  (On further reflection, This is probably because it doesnt reach the "Start REdording diff. RTTs, stage.) not getting to logging.info("start recording diff. RTTs (ts={})".format(ts))


* Currently it looks like the first machine to startup often has the kafka service fail.  Im pretty sure this is because zookeeper doesnt start up fast enough, so the kafka connection times out.  Changed zookeeper.connection.timeout value in the kafka server config file to 30 seconds as opposed to the original 6, this should do it, but remains to be seen

* need to check how similar the config files can be


* as we get into publishing bigger messages, likely going to need to tweak max message size configurations
     in Producer: max.request.size (in the producer                           config in the program itself)

     in Consumer: max,partition.fetch.bytes in program consumer
     
     in Broker:  message.max.bytes

* Also, reading a lot about how Kafka is supposed to work,in that its most effective for a very large amount of small messages, rather than a small amount of large messages. Can we break our current method into many smaller forms?

NOTE: To start raclette.py use:
python3 raclette/raclette.py -C conf/asc-start.conf
