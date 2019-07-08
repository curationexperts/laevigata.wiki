Monthly, we receive a new export of registrar data from Emory. This usually comes in the form of a freshdesk ticket. Here's what to do with it. We're going to run the file against all three servers, to ensure there's no problem with it before we run it in production. 

1. Download the file attached to the ticket. It will have a name like `registrar_data_20181212.json` where the number represents a date.
2. Copy it to qa: 
   ```  
    scp registrar_data_20181212.json deploy@qa-etd.library.emory.edu:/opt/laevigata/current/config/emory
   ```
3. Connect to the box as the deploy user. Change directory to where you just copied the data file:
   ```
   ssh deploy@qa-etd.library.emory.edu
   cd /opt/laevigata/current/config/emory
   ```
4. We use a symbolic link to specify the current version of the registrar data. Remove the previous symbolic link and create a link to the file you just uploaded:
   ```
   rm registrar_data.json
   ln -s registrar_data_20181212.json registrar_data.json
   ```
5. Run the graduation job via nohup so it won't fail if your ssh connection goes away:
   ```
   cd /opt/laevigata/current
   RAILS_ENV=production nohup bundle exec rake emory:graduation &
   ```
6. It might take awhile to process the file. You can follow progress by tailing the log file:
   ```
   cd /opt/laevigata/current/log
   tail -f production.log
   ```
   The expected output will look something like this:
   ```
   W, [2019-01-16T14:42:52.878584 #5950]  WARN -- : Running GraduationService with file /opt/laevigata/shared/config/emory/registrar_data.json
   W, [2019-01-16T14:42:52.878692 #5950]  WARN -- : Graduation service: Running graduation service with file /opt/laevigata/shared/config/emory/registrar_data.json
   W, [2019-01-16T14:42:52.878746 #5950]  WARN -- : Graduation service: found registrar data
   ```
7. Assuming everything finishes with no errors, do the same thing with stage and production!

8. PRODUCTION ONLY: When some students graduate, the system uploads a package containing their ETD to proquest. Connect to the ProQuest SFTP end point (credentials [here](https://github.com/curationexperts/in-house/wiki/Laevigata)). If there have been works uploaded during this data load, email Lewis Kreutzer (a.k.a. Buddy): `Lewis.Kreutzer [at] proquest [dot] com` (and copy Fran, Colin and Mark) and let him know there are ETDs to process. The system *should* send an automated email saying this but it seems to not always work, so it's a good idea to follow up manually.