Setting up a belongs_to/ has_many relationship in the model is really easy!  It's the views that suck really!

#### has_many/ belongs_to (Basic)

(app/models/warrior.rb)
```
class Warrior < ActiveRecord::Base
  has_many :items
end
```

(app/models/item.rb)
```
class Item < ActiveRecord::Base
  belongs_to :warrior
end
```

What does this enable?  Here's code that will now work:

```
>  warrior.items.count # => 0
   warrior.items.create(name: "sword")
   item = Item.last
   item.warrior # =>  (will return the warrior who owns this item)
```

Just remember that the child table (the things marked to `belong_to`) will be the table with the foreign key (`warrior_id`).  



#### has_many/ through

I'm not writing this section due to time constraints


#### has_one/ belongs_to

For this kind of relationship, just remember the `belongs_to` model is ALWAYS the one with the foriegn key entry in it's table (has_many, belongs_to relationships are more obviously straight forward).  

(app/models/warrior.rb)
```
class Warrior < ActiveRecord::Base
  has_one :sidekick
end
```

(app/models/sidekick.rb)
```
class Sidekick < ActiveRecord::Base
  belongs_to :warrior
end
```

