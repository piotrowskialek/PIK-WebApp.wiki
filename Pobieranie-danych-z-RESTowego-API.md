Dane pobierane są ze strony openexchangerates.org, która udostępnia restowe API, zwracając JSONa próbkowanego co godzinę:

{
  "disclaimer": "Usage subject to terms: https://openexchangerates.org/terms",
  "license": "https://openexchangerates.org/license",
  "timestamp": 1496527210,
  "base": "USD",
  "rates": {
    "AED": 3.672896,
    "AFN": 67.9205,
    "ALL": 118.85,
     .
     .
     .
    "ZMW": 9.302003,
    "ZWL": 322.322775
  }
}


Na potrzeby testowania do bazy zapisujemy 20 rekordów, których timestamp się zmienia co 3600 sekund (godzinę).
Powyższa struktura jest reprezentowana przez klasę Latest, a w niej jest Rates w której są kursy poszczególnych walut.

