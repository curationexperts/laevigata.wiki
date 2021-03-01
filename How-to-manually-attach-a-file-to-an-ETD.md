Sometimes a student wants to attach a secondary file to their ETD that is too large to be uploaded via the web form. Follow this guide for that situation. 

  1. Emory staff will provide a link to a onedrive file in a freshdesk ticket; the person who picks up the work will need to request access to that onedrive file.  
  1. Perform this entire operation first on qa-etd to ensure it works before doing it on production.  
      >NOTE: you may need a recent replica of production data on qa-etd in order for the submission to be present in the repository.
  2. You will need:
      1. The file to be attached
      2. The id of ETD to which it should be attached
  3. Upload the file to the system via scp: `scp MY_BIG_FILE deploy@qa-etd.library.emory.edu:/tmp`
  4. Open a rails console on the system: `cd /opt/laevigata/current; RAILS_ENV=production bundle exec rails c`
  5. Find the ETD and attach the file, like this:

    
    etd = Etd.find('ID_OF_ETD')
    user = ::User.find_by(ppid: etd.depositor)
    big_file = File.open("/tmp/MY_BIG_FILE")
    uploaded_file = Hyrax::UploadedFile.create(user: user, file: big_file, pcdm_use: 'supplementary')
    attributes_for_actor = { embargo_length: etd.embargo_length, uploaded_files: [uploaded_file.id] }
    ability = ::Ability.new(user)
    env = Hyrax::Actors::Environment.new(etd, ability, attributes_for_actor)
    Hyrax::CurationConcern.actor.update(env)