Welcome to the leipzig_cts wiki!

## Force Refresh of corpora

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

## Update the UI

- Go to https://github.com/OpenGreekAndLatin/leipzig_cts/blob/master/modules/capitains/templates/requirements-py3.txt.erb
- Find the line starting with `-e git+https://github.com/OpenGreekAndLatin/cts_leipzig_ui.git`
- In this line, replace the hash. For example, `-e git+https://github.com/OpenGreekAndLatin/cts_leipzig_ui.git@a3a09fc#egg=cts_leipzig_ui` could become `-e git+https://github.com/OpenGreekAndLatin/cts_leipzig_ui.git@abcabcf#egg=cts_leipzig_ui`
- Commit.