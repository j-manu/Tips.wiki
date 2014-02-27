**Enable Debug Output**

```ruby
module Google
  class APIClient
    module Logging
      def logger
        logger = Logger.new(STDOUT)
        logger.level = Logger::DEBUG
        logger
      end
    end
  end
end
```