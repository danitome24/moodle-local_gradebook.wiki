https://github.com/ccle/moodle-automated-testing/wiki/Writing-your-first-custom-step


## Execució de testos
Execució només dels testos del meu plugin: `vendor/bin/behat -vv --config /var/www/html/behat/behat/behat.yml --tags=@local_gradebook`

## Requeriments d'execució:

Prèviament a l'execució dels testos hem de fer els dos següents passos:

Es recomanable executar abans la següent comanda: `php admin/tool/behat/cli/init.php`

Executar en una consola la següent comanda: `java -jar /home/dtomefer/Descargas/selenium-server-standalone-2.53.1.jar`.

Executar en una consola (a la home de moodle) la següent comanda: `php -S 127.0.0.1:8000`