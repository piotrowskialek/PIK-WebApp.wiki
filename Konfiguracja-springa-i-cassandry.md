Stworzenie konfiguracji Cassandry jako beana Springa pozwala na dostęp do koniecznych elementów interfejsu bazy z każdego miejsca w kodzie.
@Configuration sygnalizuje, że adnotowana klasa będzie zwracała więcej niż jednego beana. W naszym przypadku 5:
`
public CassandraClusterFactoryBean cluster() - odpowiada za podłączenie do klastra cassandry (localhost)

public CassandraMappingContext mappingContext() - odpowiada za wczytanie klas mapujących encje i UDT

public CassandraConverter converter() - jak wyżej

public CassandraSessionFactoryBean session() - podłączenie do konkretnej bazy/keyspace

public CassandraOperations cassandraTemplate() - obiekt pozwalający wysyłać zapytania do bazy, owinięty w DAO
`

Dla wygody, adnotujemy jako @Component także CassandraDAO.

