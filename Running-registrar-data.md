# Current Process
Use the "Process Registrar Data" in the Admin Dashboard to upload CSV files provided by the Emory Regitstrar's Office.

<img width="1603" alt="image" src="https://github.com/curationexperts/laevigata/assets/3064318/410ac552-1975-4ba1-8cf0-0c399d3a3ae5">



# Older Releases - v12.21.2 and earlier 
Monthly, we receive a new export of registrar data from Emory. The registrar data dump should be attached to a freshdesk ticket. Generally, we will want to restore a production backup to the QA environment and do a test run on QA first, to ensure there's no problem with it before we run the data in production. 

1. Download the file attached to the ticket. It will have a name like `registrar_data_20181212.json` where the number represents a date.
2. Copy it to the server(s) - you may want to do a test run on QA or Staging first: 
   ```  
    scp registrar_data_20181212.json deploy@qa-etd.library.emory.edu:/opt/laevigata/current/config/emory
   ```
3. Connect to the server as the deploy user.
   ```
   ssh deploy@qa-etd.library.emory.edu
   ```

4. Run the graduation rake task. You'll also need to Set the `REGISTRAR_DATA_PATH` environment variable to point to the data file you uploaded in step 2:
   ```
   export REGISTRAR_DATA_PATH=/opt/laevigata/current/config/emory/registrar_data_20220404.json
   cd /opt/laevigata/current && RAILS_ENV=production bundle exec rake emory:graduation
   ```

5. You should see output from the process displayed in your terminal session.  It will also be logged to the `production.log` on the server. The expected output will look something like this:
   ```
   W, [2022-04-26T16:47:10.608941 #312801]  WARN -- : Graduation service: Running graduation service with file /opt/laevigata/current/config/emory/registrar_data_20220404.json
   W, [2022-04-26T16:47:11.609835 #312801]  WARN -- : Graduation service: There are 85 ETDs approved for graduation
   W, [2022-04-26T16:47:11.645978 #312801]  WARN -- : Graduation service:  - ETD: hm50ts77s, registrar key: P#######-UCOL-LIBAS, msg: "PPID not found in registrar data"
   W, [2022-04-26T16:47:11.681998 #312801]  WARN -- : Graduation service:  - ETD: hh63sx05h, registrar key: P#######-GSAS-MS, msg: "no match. Other records with matching PPID: P5171792-GSAS-PHD ( )"
   I, [2022-04-26T16:47:11.750945 #312801]  INFO -- : Graduation service:  - ETD: qz20st74k, registrar_key: P#######-THEO-DM, msg: "awarded", graduation_date: "2021-05-27"
   . . . etc . . .
   W, [2022-04-26T16:47:11.825518 #312801]  WARN -- : Graduation service: There are 1 approved ETDs with graduation dates recorded in registrar data
   W, [2022-04-26T16:47:11.825684 #312801]  WARN -- : Graduation service:  - Awarding degree for ETD qz20st74k as of 2021-05-27
   W, [2022-04-26T16:47:11.825834 #312801]  WARN -- : Graduation service: Published 1 ETDs
   ```
 
6. When the job is finished and there are no errors, do the same thing on production!

7. Once you've run the job in production, look for the final log line that says something similar to the example below.  Copy that listed file to the Google Drive gradaution report folder, add a link to file to the corresponding freshdesk ticket, and mark the issue as resolved so that we can review it at the next monthly check-in with Emory.
    ```
    W, [2022-08-02T15:51:54.063179 #550870]  WARN -- : Results saved to /opt/laevigata/releases/20220726221348/log/graduation-2022-08-02T19:51:53.csv
    ```

8. PRODUCTION ONLY: When some students graduate, the system uploads a package containing their ETD to proquest. Connect to the ProQuest SFTP end point (credentials [here](https://github.com/curationexperts/in-house/wiki/Laevigata)). If there have been works uploaded during this data load, email Lewis Kreutzer (a.k.a. Buddy): `Lewis.Kreutzer [at] proquest [dot] com` (and copy Fran, Colin and Mark) and let him know there are ETDs to process. The system *should* send an automated email saying this but it seems to not always work, so it's a good idea to follow up manually.

===================

### Prior to release 12.17.0
You'll also need to link or copy the `REGISTRAR_DATA_PATH` file to the `registrar_data.json` file.  The earlier graduation code runs much slower, sow you may also want to run it in a `screen` session:

   ```
   export REGISTRAR_DATA_PATH=/opt/laevigata/current/config/emory/registrar_data_20220404.json
   rm /opt/laevigata/current/config/emory/registrar_data.json 
   ln -s $REGISTRAR_DATA_PATH /opt/laevigata/current/config/emory/registrar_data.json
   cd /opt/laevigata/current
   # optional - screen # then hit enter to get back to your command prompt
   RAILS_ENV=production bundle exec rake emory:graduation
   ```