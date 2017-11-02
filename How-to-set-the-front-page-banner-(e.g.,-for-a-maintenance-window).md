In the rails console:
```ruby
2.3.3 :017 > ContentBlock.all
  ContentBlock Load (0.2ms)  SELECT "content_blocks".* FROM "content_blocks"
 => #<ActiveRecord::Relation [#<ContentBlock id: 1, name: "featured_researcher", value: nil, created_at: "2017-08-01 20:31:10", updated_at: "2017-08-01 20:31:10", external_key: nil>, #<ContentBlock id: 2, name: "marketing_text", value: nil, created_at: "2017-08-01 20:31:10", updated_at: "2017-08-01 20:31:10", external_key: nil>, #<ContentBlock id: 3, name: "announcement_text", value: nil, created_at: "2017-08-01 20:31:10", updated_at: "2017-08-01 20:31:10", external_key: nil>]>
2.3.3 :018 > cb = ContentBlock.find('3')
  ContentBlock Load (0.2ms)  SELECT  "content_blocks".* FROM "content_blocks" WHERE "content_blocks"."id" = ? LIMIT ?  [["id", 3], ["LIMIT", 1]]
 => #<ContentBlock id: 3, name: "announcement_text", value: nil, created_at: "2017-08-01 20:31:10", updated_at: "2017-08-01 20:31:10", external_key: nil>
2.3.3 :019 > cb.value = "The system will be unavailable from blah blah until blah blah."
 => "hello"
2.3.3 :020 > cb.save
   (0.3ms)  begin transaction
  SQL (3.0ms)  UPDATE "content_blocks" SET "value" = ?, "updated_at" = ? WHERE "content_blocks"."id" = ?  [["value", "hello"], ["updated_at", "2017-11-02 22:12:01.211289"], ["id", 3]]
   (1.8ms)  commit transaction
 => true
```