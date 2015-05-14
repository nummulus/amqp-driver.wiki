```
amqp {
  host = localhost
  
  defines {
    serviceName = Service
  
    myOperation {
      queue = myOperation
      durable = true
      exclusive = false
      autoDelete = false
      autoAcknowledge = false
    }
  }
  
  uses {
    TestService {
      serviceName = TestService
      
      testOperation {
        queue = TestOperation
        durable = true
        exclusive = false
        autoDelete = false
        autoAcknowledge = true
      }
    }
  }
}
```