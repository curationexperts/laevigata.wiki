This is a one-time fix, so rather than including it in the codebase the following snippet can be cut and pasted into the rails console:

```
# Find published but inactive works
suppressed_etds = []
Etd.search_in_batches({ suppressed_bsi: 'true', workflow_state_name_ssim: 'published' }, batch_size: 200) do |batch|
   batch.each do |doc|
     suppressed_etds << doc['id']
   end
end

# Activate the works and handle any outstanding embargoes if they should be expired
suppressed_etds.each do |id|
   etd = Etd.find(id)
   
   # Activate the ETD
   etd.state = Vocab::FedoraResourceStatus.active

   # Assume the work did not save correctly due to embargo validation errors; therefore deactivate the embargo
   if etd.etd.visibility = etd.visibility_after_embargo if etd.visibility_after_embargo
   etd.deactivate_embargo!
   etd.save!
   etd.file_sets.each do |fs|
     fs.visibility = etd.visibility
     fs.deactivate_embargo!
     fs.save!
   end
end
```