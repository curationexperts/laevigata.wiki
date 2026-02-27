Sometimes a student wants to attach a secondary file to their ETD that is too large to be uploaded via the web form. Follow this guide for that situation. 

  1. Emory staff should submit a FreshDesk ticket that provides the ID of the ETD and a link to the new file 
     on a cloud storage provider; if the file is not accessible to you, request access via the samvera#laevigata 
     slack channel and make a note in the ticket.
  1. Ensure you have a recent copy of production data on the QA environment that includes the ETD in question so you can
     trial-run the entire procedure before you attempt to add the large file to the production environment.
  1. Download the file from the provided link to your local system
  1. Upload the file to the qa and production servers via scp: `scp MY_BIG_FILE deploy@qa-etd.library.emory.edu:/opt/data`
     >NOTE: since these are typically large files, you'll want to ensure the system has sufficient available 
     disk space for processing.  You'll typically want to put the uploaded file on somewhere under the /opt
     directory to avoid filling the root (/) volume.
  1. Once you've successfully transferred the file to the qa and production servers, delete the local copy of the file on your system.
  1. Check the disk space on each server to make sure there is at least 2x the file size free space remaining.  If not,
     Attempting to move the file into Fedora and creating derivatives will fill the disk and cause the system to become inoperable.
  1. Open a rails console on the system: `cd /opt/laevigata/current; RAILS_ENV=production bundle exec rails c`
     >NOTE: Perform this entire operation first on qa-etd to ensure it works before doing it on production.  
  1. Find the ETD and attach the file, like this:
     ```
     etd = Etd.find('ID_OF_ETD')
     big_file = File.open("/opt/data/MY_BIG_FILE")
     user = ::User.find_by(ppid: etd.depositor)
     ability = ::Ability.new(user)
     uploaded_file = Hyrax::UploadedFile.create(user: user, file: big_file, pcdm_use: 'supplementary')
     attributes_for_actor = { embargo_length: etd.embargo_length, uploaded_files: [uploaded_file.id] }
     env = Hyrax::Actors::Environment.new(etd, ability, attributes_for_actor)
     Hyrax::CurationConcern.actor.update(env)
     ```
  1. Once the file or files have been attached, add a review comment (in the ETD application itself) to notify the student and 
     approver that the file has been attached.

  1. [OPTIONAL] If the file thumbnails do not appear after a reasonable amount of time, you can manually generate derivatives as follows:
     ```
     file_set = etd.file_sets.find{|fs| fs.primary?} # i.e. the FileSet you want to regenerate thumbnails for 
     file_id =  file_set.files.first.id # assumes the first attached file is the representative for the file_set
     filename = Hyrax::WorkingDirectory.find_or_retrieve(file_id, file_set.id)
     file_set.create_derivatives(filename)
     ```