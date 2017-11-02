1. Copy the current admin_sets.yml file from the production server to your local instance of Laevigata. It's in `/opt/laevigata/shared/config/emory/admin_sets.yml`
2. Edit it as requested
3. Run `bundle exec rake db:seed` locally to ensure everything loads as expected. You're mainly checking to make sure there are no syntax errors in the config file. 
3. `scp admin_sets.yml deploy@qa-etd.library.emory.edu`
4. `cd /opt/laevigata/shared/config/emory/`
5. `mv admin_sets.yml admin_sets.yml-TODAY-S_DATE`
6. `cp /tmp/admin_sets.yml .`
7. `cd /opt/laevigata/current`
8. `RAILS_ENV=production bundle exec rake db:seed`
