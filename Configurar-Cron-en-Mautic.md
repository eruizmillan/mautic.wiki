[Configurar cron de Mautic en Linux](https://www.howtoforge.com/a-short-introduction-to-cron-jobs)

Process Email Queue
If the system is configured to queue emails to the filesystem, a cron job is required to process them.

`php /path/to/mautic/app/console mautic:emails:send`

Fetch and Process Monitored Email
If using the Bounce Management,

`php /path/to/mautic/app/console mautic:email:fetch`

Social Monitoring
If using the Social Monitoring,

`php /path/to/mautic/app/console mautic:social:monitoring`

