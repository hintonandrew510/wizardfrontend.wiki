$ curl -Is http://www.droptips.com | head -n 1

/etc/cron.hourly	First minute of every hour
/etc/cron.daily	        Between 3:05 AM to 10.55 PM each day

One of many:

if curl -s --head  --request GET https://example.com | grep "200 OK" > /dev/null; then 
   echo "mysite.com is UP"
else
   echo "mysite.com is DOWN"