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
