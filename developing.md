Caravel provides some usefull commands for core developers.

`php artisan build` will compile and copy js and less/css assets as needed. It also detects file changes so it's usefull to keep it running if you're changing js / less core files

`php artisan test [append]` Will run the Caravel tests. The `append` option translates to behat --append-snippets 