**Find line number of method definition**

```ruby
#1.9
Rails.logger.method(:info).source_location

#1.8
m = 2.days.method(:ago)
m.__file__
m.__line__
```