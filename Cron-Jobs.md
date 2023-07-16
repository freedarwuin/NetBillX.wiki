Cronjob will execute expired customer, this is important



Run

```bash
crontab -e
```

this will run every 4 hours

```bash
0 */4 * * * cd /path/to/phpnuxbill/system/ && php -f cron.php
```

if you create hourly voucher, maybe you need to run every 5 minutes

```bash
*/5 * * * * cd /path/to/phpnuxbill/system && php -f cron.php
```

another example [crontab.guru](https://crontab.guru/examples.html)

i dont know about windows, maybe using Scheduller, just search google