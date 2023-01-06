Sometimes after a user graduates, and we try to send their graduation notifications, we'll discover a bad post-graduation email. You can find bounced email addresses in an S3 bucket on the Emory AWS account at https://s3.console.aws.amazon.com/s3/buckets/etd-bounced-email.library.emory.edu/?region=us-east-1&tab=overview.
Let Emory staff know about the bounce and see if they can get the updated address. 

## Option 1: Deactivate the user
Find the problem ETD and deactivate the corresponding user via the console
```
bouncer = Etd.where(post_graduation_email: "#{address from SES notification here}").first. 
u = User.where(ppid: bouncer.depositor).first
u.destroy # deactivates the user record and prevents future e-mail notifications from being sent
```

## Option 2: Get a correct email address
If you can get an updated email address, fix the record and re-run the GraduationJob.
```
etd = Etd.find('qv33rw698')
etd.post_graduation_email = ["corrected@example.com"]
GraduationJob.perform_now(etd.id, etd.degree_awarded)
```

## Option 3: [DEPRECATED] Do not send further emails
If you can't get an updated email address, add the address to the file in `config/emory/do_not_send.yml`