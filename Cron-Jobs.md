# EXPIRED AND AUTO RENEWAL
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

# REMINDER

This will send reminder for user every 7 AM

```bash
0 7 * * * cd /path/to/phpnuxbill/system && php -f cron_reminder.php
```