0. If you are *removing* anyone from a workflow role, you can delete them from the workflow roles UI, but you will also need to update the `config/emory/admin_sets.yml` file, preferrably by updating [approvers template in emory-cm](https://github.com/curationexperts/emory-cm/blob/main/roles/update_approvers/templates/admin_sets.yml); otherwise, they will be re-added next time you deploy.  

>NOTE: In the rare case you need to remove a user entirely, see [this guide](How-to-Remove-a-User).

1. Check out Emory ansible configuration, `emory-cm`:
  ```
  git clone --recurse git@github.com:curationexperts/emory-cm.git
  ```
2. Edit the file `roles/update_approvers/templates/admin_sets.yml` to add an approver. Edit the file `roles/update_approvers/templates/superusers.yml` to add a superuser.  Commit your changes with a message recording what change was requested and by who, preferably with a ticket number from freshdesk.
3. Run the following ansible playbook which will copy the file to the qa server and run `db:seed` to process the updates:
  ```
  ansible-playbook update_approvers.yml --extra-vars "host=qa"
  ```
4. Assuming that works okay, you can run it on staging and production:
  ```
  ansible-playbook update_approvers.yml --extra-vars "host=stage"
  ansible-playbook update_approvers.yml --extra-vars "host=prod"
  ```
5. Commit and push your changes back to `emory-cm`