Monthly, we receive a new export of registrar data from Emory. This usually comes in the form of a freshdesk ticket. Here's what to do with it. We're going to run the file against all three servers, to ensure there's no problem with it before we run it in production. 

1. Download the file attached to the ticket. It will have a name like `registrar_data_20181212.json` where the number represents a date.
2. Copy it to qa: 
   ```  
    scp registrar_data_20181212.json deploy@qa-etd.library.emory.edu:/opt/laevigata/current/config/emory
   ```
3. Connect to the box as the deploy user.
   ```
   ssh deploy@qa-etd.library.emory.edu
   ```

4. Run the graduation job via screen so it won't fail if you loose your ssh connection (or it times out).  Set the `REGISTRAR_DATA_PATH` environment variable to point to the data file you uploaded in step 2:
   ```
   screen # then hit enter to get back to your command prompt
   cd /opt/laevigata/current
   export REGISTRAR_DATA_PATH=/opt/laevigata/current/config/emory/registrar_data_20181212.json 
   ln -s /opt/laevigata/current/config/emory/registrar_data_20181212.json /opt/laevigata/current/config/emory/registrar_data.json
   RAILS_ENV=production bundle exec rake emory:graduation
   ```
5. It might take awhile to process the file. You can follow progress by detaching from the screen session and tailing the log file:
   ```
   #Ctrl-a d (to detach from the screen session)
   tail -f /opt/laevigata/current/log/production.log
   ```
   The expected output will look something like this:
   ```
   W, [2019-01-16T14:42:52.878584 #5950]  WARN -- : Running GraduationService with file /opt/laevigata/shared/config/emory/registrar_data.json
   W, [2019-01-16T14:42:52.878692 #5950]  WARN -- : Graduation service: Running graduation service with file /opt/laevigata/shared/config/emory/registrar_data.json
   W, [2019-01-16T14:42:52.878746 #5950]  WARN -- : Graduation service: found registrar data
   ```
6. When the log indicates the job is finished (or you stop seeing Graduation Job entries), resume your screen session using, close the screen session, and terminate your ssh session:
   ```
   screen -r
   exit
   exit
   ```

7. Assuming everything finished with no errors, do the same thing with stage and production!

8. PRODUCTION ONLY: When some students graduate, the system uploads a package containing their ETD to proquest. Connect to the ProQuest SFTP end point (credentials [here](https://github.com/curationexperts/in-house/wiki/Laevigata)). If there have been works uploaded during this data load, email Lewis Kreutzer (a.k.a. Buddy): `Lewis.Kreutzer [at] proquest [dot] com` (and copy Fran, Colin and Mark) and let him know there are ETDs to process. The system *should* send an automated email saying this but it seems to not always work, so it's a good idea to follow up manually.