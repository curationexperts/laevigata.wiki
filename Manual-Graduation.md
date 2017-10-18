Most of the time ETD publication will be triggered by a student's graduation, which happens via the [graduation_job](https://github.com/curationexperts/laevigata/blob/master/app/jobs/graduation_job.rb). However, sometimes you'll need to trigger this manually for some reason. In that case, just pull up the graduation job and do all of the tasks it would normally do in the rails console.

``` ruby
deploy@etd:/opt/laevigata/current$ RAILS_ENV=production bundle exec rails c
irb(main):001:0> etd = Etd.find('1c18df763')
irb(main):002:0> etd.graduation_date = ["Spring 2017"]
irb(main):012:0> graduation_date = Date.new(2017, 05, 01).to_s
=> "2017-05-01"
irb(main):013:0> etd.degree_awarded = graduation_date
=> "2017-05-01"
irb(main):014:0> etd.state = Vocab::FedoraResourceStatus.active
irb(main):015:0> work_global_id = etd.to_global_id.to_s
irb(main):016:0> entity = Sipity::Entity.where(proxy_for_global_id: work_global_id).first
irb(main):028:0> Hyrax::Workflow::DegreeAwardedNotification.send_notification(entity: entity, comment: '', user: ::User.where(ppid: WorkflowSetup::NOTIFICATION_OWNER).first, recipients: nil)
irb(main):028:0> etd.save
```

Note: you might need to set the embargo, too. Follow the script in the graduation job.

At this point the ETD has a degree_awarded date, it has been published, notifications have been sent, and if it is open access it should be visible on the front page of the application.

### If the owner doesn't match
It may be that the work was deposited by someone other than the author of the work. If so, you'll need to make or find the account of the person who should own it, make sure they have a User object, and transfer ownership.

E.g., on the rails console:
```
user = User.new
user.ppid = GET THE REAL PPID IF POSSIBLE, OTHERWISE USE SOMETHING FAKE
user.display_name = THE NAME OF THE AUTHOR
user.save
work = Etd.find('NOID OF THE WORK')
work.members.first.depositor = user.ppid
work.members.first.save
work.depositor = user.ppid
work.save
```