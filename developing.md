Caravel provides some usefull commands for developers.

- `build` runs the build script and launches a live reload server at port 3000
- `seed`	 cleans existing records and re-seeds the database"
- `behat` Launches a headless browser and runs tests. Failed tests generate screenshots that are saved at test-results/.   
- `dumpdb` dumps the database to a file at /vagrant/dbdumps/
- `importdb` imports last dumped database
- `update` re-runs the provision script updating any old packages from the vm and from caravel 