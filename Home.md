Welcome to the leipzig_cts wiki!

# Force Refresh of corpora

Login to cts.dh.uni-leipzig.de

```bash
# We need to cut the server just in case
/etc/init.d/gunicorn stop
# We go to the capitains APP server
cd /local/www-data/capitains-app
# We flush the database
sudo venvs/bin/python manager.py flush_both
# We parse the inventory
sudo venvs/bin/python manager.py parse
# We can parse the references as well, to speed up the first accesses
sudo venvs/bin/python manager.py process_reffs
# We make sure REDIS saved everything
sudo redis-cli SAVE
# We restart the server
sudo /etc/init.d/gunicorn restart
```