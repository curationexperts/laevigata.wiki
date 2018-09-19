1. Get the registrar data file from Emory. It should be called something like `registrar_data_20180309.json`.

2. Copy it to the expected location:
```
scp registrar_data_xxx.json deploy@etd.library.emory.edu:/opt/laevigata/shared/config
```

3. Update the symlink to point at the new file:
```
rm registrar_data.json
ln -s registrar_data_20180309.json registrar_data.json
```

4. As the deploy user, run the graduation job:
```
deploy@etd:/opt/laevigata/current$ RAILS_ENV=production bundle exec rake emory:graduation
```
