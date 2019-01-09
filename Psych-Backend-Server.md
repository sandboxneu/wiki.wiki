**WIP**

I roughly followed [this tutorial](https://kjaer.io/travis/)

Git bare repo is in i/var/www/psych-backend/src.git

**Important:** The server-side post-receive hook:
```bash
#!/bin/bash

echo ‘post-receive: Triggered.’

cd /var/www/psych-backend/live

echo ‘post-receive: git check out…’

git --git-dir=/var/www/psych-backend/src.git --work-tree=/var/www/psych-backend/live checkout master -f

echo ‘post-receive: npm install…’

npm install \
&& echo ‘post-receive: → done.’ \
&& (pm2 delete /psych-backend-by-githook.*/ || true) \
&& NODE_ENV=production PORT=3000 FILEDIR=/var/www/psych-backend/files0 pm2 start npm --name psych-backend-by-githook0 -- start \
&& NODE_ENV=production PORT=3001 FILEDIR=/var/www/psych-backend/files1 pm2 start npm --name psych-backend-by-githook1 -- start \
&& NODE_ENV=production PORT=3002 FILEDIR=/var/www/psych-backend/files2 pm2 start npm --name psych-backend-by-githook2 -- start \
&& NODE_ENV=production PORT=3003 FILEDIR=/var/www/psych-backend/files3 pm2 start npm --name psych-backend-by-githook3 -- start \
&& echo ‘post-receive: app started successfully with pm2.
```