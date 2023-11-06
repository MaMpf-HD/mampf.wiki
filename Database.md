We use **PostgreSQL** as database.


## pgadmin
For development, we set up pgadmin to ease working with the PostgreSQL database.

Access on [`localhost:5050`](http://localhost:5050/) with these credentials:

- Mail: `admin@mampf.edu`
- Pass: `pgmampf`

Once you have successfully logged in, you might be prompted to enter a password to connect to the database. **Just enter no password and click ok**. Note that passwords cannot be exported/imported as config, see [here](https://www.pgadmin.org/docs/pgadmin4/latest/import_export_servers.html#json-format):

> Password fields cannot be imported or exported.

That's why you get this "Enter password" popup (but only once when the pgadmin Docker container is freshly initialized).

---

You can find the tables under `mampf > Schemas > public > Tables`. then, right-click on a table name and choose "View/Edit Data".

![image](https://github.com/MaMpf-HD/mampf/assets/37160523/344d9a2f-7e0b-435a-aaa4-dce9d4dcd006)
