# VENCIDO Y RENOVACIÓN AUTOMÁTICA
Cronjob ejecutará el cliente expirado, esto es importante



Correr

```bash
crontab -e
```

Esto se ejecutará cada 4 horas

```bash
0 */4 * * * cd /path/to/NetBillX/system/ && php -f cron.php
```

Si creas un cupón por hora, tal vez necesites que se ejecute cada 5 minutos.

```bash
*/5 * * * * cd /path/to/NetBillX/system && php -f cron.php
```

otro ejemplo [crontab.guru](https://crontab.guru/examples.html)

No sé sobre Windows, tal vez use Scheduller, solo busque en Google

# RECORDATORIO

Esto enviará un recordatorio al usuario cada 7 a. m.

```bash
0 7 * * * cd /path/to/NetBillX/system && php -f cron_reminder.php
```