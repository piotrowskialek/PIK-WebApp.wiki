1. ssh -> galera ->pik07
2. cd /home/bboczek/wildfly/wildfly/wildfly-10.1.0.Final/bin
3. ps -A | grep standalone.sh # jak stoi to goto 5
4. ./standalone.sh &
5. sudo ./jboss-cli.sh --connect # po zalogowaniu jesteśmy na standalone@localhost:9990 a przynajmniej powinniśmy być
6. deploy /home/bboczek/PIK_APP/build/libs/PIK_APP-0.0.1-SNAPSHOT.war #o ile już tam jest zbudowany war
7. ctrl c
