If you are working only on the front end, you can do the following steps to launch all the components of the system in background:

	mongod &

	sudo nginx

	gokk
	./bin/standalone.sh &

	goschema
	mvn play2:run &

	gorepo
	mvn play2:run &

	goterminology
	mvn play2:run &

	gotemplate
	mvn play2:run &

	goeditor
	gulp

