Sometimes a student wants to attach a file to their ETD that is too large to be uploaded via the web form. Ideally, this would then be handled by Emory staff via box.com, but sometimes that fails too and we have to do it manually. Follow this guide for that situation. 

  1. Perform this entire operation first on qa-etd to ensure it works before doing it on production.
  2. You will need:
      1. The file to be attached
      2. The ETD to which it should be attached
      3. Whether this is a primary or secondary file. This example will assume it is a secondary file because generally speaking primary files are PDFs and are not very big.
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