Welcome to the family_blog_practice wiki!

This is about how to init & run this project.

You should install `Node.js`, `npm`, `git`, `MySQL`, `pm2`,

### 1. run `git clone http://github.com/Aaaaiiiiiee/family_blog_practice.git`
> <p>if you want, you can delete fakePage directory</p>
> `rm -rf fakePage`

### 2. run `npm install`
> `npm install pm2 -g` too!!

### 3. make MySQL USER and Make/Update `lib/secret.js`(from `lib/secret.template`)
> <p>`cp lib/secret.template lib/secret.js`</p>
> <p>And Update mysql `user` and `password` after you make</p>
> <p>If you want to know about how to create MySQL User, search `how to make user in mysql`</p>
> <p>[i like this page...](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql)</p>

### 4. `ALTER USER ''@'' IDENTIFIED WITH mysql_native_password BY '';`

### 5. run `node makeDatabase.js`

### 6. Make PORT(web, DB) usable
> <p>change code in `main.js` `port = 80`</p>
> <p>make sure you open DB ports</p>

### 7. Make key about https server
> [docs](https://nodejs.org/en/knowledge/HTTP/servers/how-to-create-a-HTTPS-server/)

### 8. RUN `pm2 start main.js --watch --ignore-watch="public/* sessions/* .git/*"  --no-daemon`
> you can add ignore directory on options.