Jest beanem i to nawet dobrze wstrzykiwanym, można @Autowirować.

`
public void saveLatest(Latest latest); do zapisywania pojedynczego POJO.

public void saveFew(Collection<Latest> collection); woła saveLatest dla każdego elementu kolekcji

public Latest readOne(int timestamp); select po timestampie

public List<Latest> readAll(); SELECT * FROM Latest;

public Latest readOneWithCurrName(int timestamp, String name); select po timestampie i nazwie waluty

public List<Double> getPricesWithTimestampRange(String name, int timestampStart, int timestampEnd); zaokrągla do najbliższego timestampa.
`