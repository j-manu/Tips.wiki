**Find line number of method definition**

```ruby
#1.9
Rails.logger.method(:info).source_location

#1.8
m = 2.days.method(:ago)
m.__file__
m.__line__

```

**Benchmark**

```ruby
require 'benchmark'
Benchmark.bm do |x|
 x.report('type a') { do stuff }
 x.report('type b') { do stuff }
end
```

**Get memory usage in MB of current process**

```ruby
def mem   
  pid, size = `ps ax -o pid,rss | grep -E "^[[:space:]]*#{$$}"`.strip.split.map(&:to_i)      
  puts "#{pid} #{(size/1024).to_i}"
end
```

* You can use `:key: value` in YAML to get the keys as symbols. Sidekiq config needs to be in this format for settings to take effect
* `str.scrub` doesn’t always work.
  ```ruby
  'bb'.force_encoding('UTF-32').scrub('')
  # Resultins in exception
  # Encoding::CompatibilityError: incompatible character encodings: UTF-32 and UTF-8

  # Use this instead
  'bb'.force_encoding('UTF-32').encode('UTF-8', undef: :replace, invalid: :replace, replace: '')
  ```
