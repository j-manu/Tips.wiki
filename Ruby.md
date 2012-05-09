**Find line number of method definition**

```ruby
#1.9
Rails.logger.method(:info).source_location

#1.8
m = 2.days.method(:ago)
m.__file__
m.__line__

def w
end
```

**Benchmark**

```ruby
require 'benchmark'
Benchmark.bm do |x|
 x.report('type a') { do stuff }
 x.report('type b') { do stuff }
end
```