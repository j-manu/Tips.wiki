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

**Analytics Service Account**

```
The service account email needs to be added as a user in Google Analytics. 
Without it API calls will fail with "insufficient scope" or similar
```
