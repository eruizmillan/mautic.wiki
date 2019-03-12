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

#!/usr/bin/python

import MySQLdb, os, sys

if os.stat('/tmp/whmcs_data').st_size < 5:
       sys.exit(0)

db = MySQLdb.connect("94.247.31.107","whmcs","unPass!3124","mautic_141",charset="utf8", use_unicode=True)
cursor = db.cursor()

### Synchronize database with Mautic

#!/usr/bin/python

import MySQLdb, os, sys

if os.stat('/tmp/whmcs_data').st_size < 5:
       sys.exit(0)

db = MySQLdb.connect("94.247.31.107","whmcs","unPass!3124","mautic_141",charset="utf8", use_unicode=True)
cursor = db.cursor()


with open('/tmp/whmcs_data', 'r') as file:
       for line in file:
               i = "insert into mk141_leads(owner_id,status,is_published,created_by,created_by_user,points,email,firstname,lastname,company,mobile,state,country,signup_date,last_login) values (4,'Active',1,4,'Fabio gallese',0,'"
               i += line.split("|")[3]+"','"
               i += line.split("|")[0]+"','"
               i += line.split("|")[1]+"','"
               i += line.split("|")[2]+"','"
               i += line.split("|")[6]+"','"
               i += line.split("|")[8].strip("\n")+"','"
               i += line.split("|")[7]+"',"
               i += "now(),"
               i += "now())"
               print i
               cursor.execute(i)

db.commit()
db.close()

fo = open("/tmp/whmcs_data", "rw+")
fo.truncate()
fo.close()

