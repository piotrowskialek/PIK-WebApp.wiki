Testy są skonfigurowane, odpalają się przy budowaniu, ale keszują się po pierwszym pomyślnym zbudowaniu i potem nie odpalają. Trzeba ręcznie odpalić `gradle build --rerun-tasks`. Budują się też na jenkinsie.

Zależności gradlowe:
`	testCompile("org.junit.jupiter:junit-jupiter-api:5.0.0-M4")
	testRuntime("org.junit.jupiter:junit-jupiter-engine:5.0.0-M4")
`
Plugin gradlowy:
`.      apply plugin: 'org.junit.platform.gradle.plugin'
`