***

### Aaron Patterson   omg why my code is so slow

#### Tools
* rubyprof
* minitest/benchmark 
* perftools

#### Tips
* attr_reader faster than defining a method
* proc.call slower than some_object.call because proc has to keep track of state it was in when it was created.
* define_method slower than class_eval !!
* methods which has an explicit block parameter slower than implicit methods

```ruby
def explicit &block
end

def implicit
  yield
end
```


***


### Stack smashing - railsconf 2012

* Use internal dns to failover master to slave for mysql and other processes
* Modify capistrano to not recompile if assets haven't changed