* Currently it looks like the first machine to startup often has the kafka service fail.  Im pretty sure this is because zookeeper doesnt start up fast enough, so the kafka connection times out.  Changed zookeeper.connection.timeout value in the kafka server config file to 30 seconds as opposed to the original 6, this should do it, but remains to be seen

* need to check how similar the config files can be

* consume the ripe data into the raclette code.

