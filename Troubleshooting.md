# Troubleshooting


<details>
<summary>STORAGE  [initandlisten] exception in initAndListen: IllegalOperation: Attempted to create a lock file on a read-only directory: /data/db, terminating</summary>
<br>
Run the below on your database directory to change its permissions.

```bash
`sudo -S -u ${USER} chown -R "$(id -u):$(id -g)" .ros/topic_store/database/`
```
</details>

<details>
<summary>ts_mongodb_server exited with code 100
</summary>
<br>
Run the below on your database directory to change its permissions.

```bash
`sudo -S -u ${USER} chown -R "$(id -u):$(id -g)" .ros/topic_store/database/`
```
</details>