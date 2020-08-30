```
# enable email notifications for ckan
# more details => https://docs.ckan.org/en/2.8/maintaining/email-notifications.html
# edit the CKAN configuration file
sudo nano /etc/ckan/ckan/production.ini

###############################################################################
# adjust below to your email settings
ckan.activity_streams_enabled = true
ckan.activity_streams_email_notifications = true
ckan.email_notifications_since = 2 days
email_to = admin@myckan.site
error_email_from = no-reply@myckan.site
smtp.server = smtp.gmail.com:587
smtp.starttls = true
smtp.user = your@gmail.com
smtp.password = thegmailpassword
smtp.mail_from = no-reply@myckan.site
ckanext.issues.send_email_notifications = true
###############################################################################

# create a cron job to send the email notifications every 10 minutes
# change to your desired frequency
sudo crontab -e
    # add to bottom
    */10 * * * * echo '{}' | /usr/lib/ckan/ckan/bin/paster --plugin=ckan post -c /etc/ckan/ckan/production.ini /api/action/send_email_notifications > /dev/null

# reload ckan settings
sudo systemctl reload apache2

# add another ckan sysadmin
/usr/lib/ckan/ckan/bin/paster --plugin=ckan sysadmin add admin2 -c /etc/ckan/ckan/production.ini
    y
    admin2@myckan.site
    password
    password

# ckan background processes supervisor setup
# more details => https://docs.ckan.org/en/2.8/maintaining/background-tasks.html
# more details => https://github.com/ckan/ckanext-harvest#setting-up-the-harvesters-on-a-production-server
# install supervisor python package
sudo -u ckan -- sh -c ". /usr/lib/ckan/ckan/bin/activate; pip install supervisor==4.1.0"

# edit ckan supervisor config file
sudo nano /etc/ckan/ckan/supervisor-ckan-worker.conf

###############################################################################
; =======================================================
; Supervisor configuration for CKAN background job worker
; =======================================================

; 1. Copy this file to /etc/supervisor/conf.d
; 2. Make sure the paths below match your setup


[program:ckan-worker]

; Use the full paths to the virtualenv and your configuration file here.
;command=/usr/lib/ckan/default/bin/paster --plugin=ckan jobs worker --config=/etc/ckan/default/production.ini
command=/usr/lib/ckan/ckan/bin/paster --plugin=ckan jobs worker --config=/etc/ckan/ckan/production.ini

; User the worker runs as.
;user=www-data
user=root


; Start just a single worker. Increase this number if you have many or
; particularly long running background jobs.
;numprocs=1
numprocs=2
process_name=%(program_name)s-%(process_num)02d


; Log files.
;stdout_logfile=/var/log/ckan-worker.log
;stderr_logfile=/var/log/ckan-worker.log
stdout_logfile=/tmp/ckan-worker_stdout.log
stderr_logfile=/tmp/ckan-worker_stderr.log


; Make sure that the worker is started on system start and automatically
; restarted if it crashes unexpectedly.
autostart=true
autorestart=true


; Number of seconds the process has to run before it is considered to have
; started successfully.
startsecs=10

; Need to wait for currently executing tasks to finish at shutdown.
; Increase this if you have very long running tasks.
stopwaitsecs = 600


; ===============================
; ckan harvester
; ===============================

[program:ckan-gather_consumer]

;command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-harvest harvester gather_consumer --config=/etc/ckan/default/production.ini
command=/usr/lib/ckan/ckan/bin/paster --plugin=ckanext-harvest harvester gather_consumer --config=/etc/ckan/ckan/production.ini

; user that owns virtual environment.
;user=ckan
user=root

numprocs=1
;stdout_logfile=/var/log/ckan/std/gather_consumer.log
;stderr_logfile=/var/log/ckan/std/gather_consumer.log
stdout_logfile=/tmp/ckan-gather_consumer_stdout.log
stderr_logfile=/tmp/ckan-gather_consumer_stderr.log
autostart=true
autorestart=true
startsecs=10

[program:ckan-fetch_consumer]

;command=/usr/lib/ckan/default/bin/paster --plugin=ckanext-harvest harvester fetch_consumer --config=/etc/ckan/default/production.ini
command=/usr/lib/ckan/ckan/bin/paster --plugin=ckanext-harvest harvester fetch_consumer --config=/etc/ckan/ckan/production.ini

; user that owns virtual environment.
;user=ckan
user=root

numprocs=1
;stdout_logfile=/var/log/ckan/std/fetch_consumer.log
;stderr_logfile=/var/log/ckan/std/fetch_consumer.log
stdout_logfile=/tmp/ckan-fetch_consumer_stdout.log
stderr_logfile=/tmp/ckan-fetch_consumer_stderr.log
autostart=true
autorestart=true
startsecs=10


[supervisord]
logfile=/tmp/supervisord.log ; (main log file;default $CWD/supervisord.log)
logfile_maxbytes=50MB        ; (max main logfile bytes b4 rotation;default 50MB)
logfile_backups=10           ; (num of main logfile rotation backups;default 10)
loglevel=info                ; (log level;default info; others: debug,warn,trace)
pidfile=/tmp/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
nodaemon=false               ; (start in foreground if true;default false)
minfds=1024                  ; (min. avail startup file descriptors;default 1024)
minprocs=200                 ; (min. avail process descriptors;default 200)
###############################################################################

# add cron job to start worker on server boot and harvest every 15 minutes
# also clean harvest logs older than 30 days daily
sudo crontab -e
    # add to bottom
    @reboot /usr/lib/ckan/ckan/bin/supervisord -n -c /etc/ckan/ckan/supervisor-ckan-worker.conf
    */15 * * * * /usr/lib/ckan/ckan/bin/paster --plugin=ckanext-harvest harvester run --config=/etc/ckan/ckan/production.ini
    @daily /usr/lib/ckan/ckan/bin/paster --plugin=ckanext-harvest harvester clean_harvest_log --config=/etc/ckan/ckan/production.ini

# run ckan worker supervisor in screen session
screen -S worker
sudo /usr/lib/ckan/ckan/bin/supervisord -n -c /etc/ckan/ckan/supervisor-ckan-worker.conf

# enable ckan page view tracking
# more details => https://docs.ckan.org/en/2.8/maintaining/tracking.html
sudo nano /etc/ckan/ckan/production.ini
    # add ckan.tracking_enabled = true under [app:main]
    [app:main]
    ckan.tracking_enabled = true

# reload ckan settings
sudo systemctl reload apache2

# summarize the ckan tracking data and rebuild search index daily
# change @daily with @hourly, @weekly, or @monthly
sudo crontab -e
    # add to bottom
    @daily /usr/lib/ckan/ckan/bin/paster --plugin=ckan tracking update -c /etc/ckan/ckan/production.ini && /usr/lib/ckan/ckan/bin/paster --plugin=ckan search-index rebuild -r -c /etc/ckan/ckan/production.ini

# load ckan spatial datasets to pycsw daily
# more details => https://docs.ckan.org/projects/ckanext-spatial/en/latest/csw.html
sudo crontab -e
    # add to bottom
    @daily /usr/lib/ckan/ckan/bin/paster --plugin=ckanext-spatial ckan-pycsw load -p /etc/ckan/ckan/pycsw.cfg -u http://myckan.site

```