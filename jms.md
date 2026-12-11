# JMS Annotations – Quick Reference

JMS (Java Message Service), now called **Jakarta Messaging**, is used to exchange messages between Java applications through queues and topics.

This guide separates **Jakarta Messaging**, **Spring JMS**, and **Jakarta Enterprise Beans (EJB)** annotations. They are related, but they are not all part of the same API.

> **Imports:** Modern Jakarta applications use `jakarta.*`. Older Java EE applications use `javax.*`. Do not mix the two namespaces in one application.

## 1. Jakarta Messaging annotations

These annotations are defined by the Jakarta Messaging API and are mainly used with container-managed resources and injection in Jakarta EE applications.

| Annotation | Meaning | Short example |
|---|---|---|
| `@JMSConnectionFactory` | Selects the JMS connection factory to use when injecting a `JMSContext`. | `@JMSConnectionFactory("jms/AppCF")` |
| `@JMSConnectionFactoryDefinition` | Declares one JMS connection-factory resource. | `@JMSConnectionFactoryDefinition(name="java:app/jms/AppCF", interfaceName="jakarta.jms.ConnectionFactory")` |
| `@JMSConnectionFactoryDefinitions` | Declares multiple connection-factory resources together. | `@JMSConnectionFactoryDefinitions({ @JMSConnectionFactoryDefinition(...) })` |
| `@JMSDestinationDefinition` | Declares one JMS destination, such as a queue or topic. | `@JMSDestinationDefinition(name="java:app/jms/Orders", interfaceName="jakarta.jms.Queue")` |
| `@JMSDestinationDefinitions` | Declares multiple JMS destinations together. | `@JMSDestinationDefinitions({ @JMSDestinationDefinition(...) })` |
| `@JMSPasswordCredential` | Supplies username and password for an injected `JMSContext` when credentials are needed. | `@JMSPasswordCredential(userName="app", password="secret")` |
| `@JMSSessionMode` | Selects the session mode for an injected `JMSContext` (for example, auto-acknowledge or transacted). | `@JMSSessionMode(JMSContext.AUTO_ACKNOWLEDGE)` |

### Example: Inject a JMSContext

```java
import jakarta.inject.Inject;
import jakarta.jms.JMSContext;
import jakarta.jms.JMSConnectionFactory;
import jakarta.jms.JMSSessionMode;

public class OrderSender {
    @Inject
    @JMSConnectionFactory("jms/AppCF")
    @JMSSessionMode(JMSContext.AUTO_ACKNOWLEDGE)
    private JMSContext context;
}
```

### Example: Declare a queue

```java
import jakarta.jms.JMSDestinationDefinition;
import jakarta.jms.Queue;

@JMSDestinationDefinition(
    name = "java:app/jms/Orders",
    interfaceName = "jakarta.jms.Queue",
    destinationName = "orders"
)
public class MessagingResources {
}
```

## 2. Spring JMS annotations

These are the annotations most commonly used in Spring Framework / Spring Boot JMS applications.

| Annotation | Meaning | Short example |
|---|---|---|
| `@EnableJms` | Enables processing of methods annotated with `@JmsListener`. | `@Configuration @EnableJms` |
| `@JmsListener` | Marks a method as a message listener for a queue or topic. | `@JmsListener(destination="orders")` |
| `@JmsListeners` | Groups multiple `@JmsListener` declarations on the same element. | `@JmsListeners({ @JmsListener(...), @JmsListener(...) })` |
| `@JmsHandler` | Marks a method as a handler in a class that uses a class-level `@JmsListener`; Spring selects a handler based on the message payload type. | `@JmsHandler public void handle(Order order)` |
| `@SendTo` | Sends a listener method's return value to the specified reply destination. | `@SendTo("orders.reply")` |

### Example: Enable and receive messages

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.jms.annotation.EnableJms;

@Configuration
@EnableJms
public class JmsConfig {
}
```

```java
import org.springframework.jms.annotation.JmsListener;
import org.springframework.stereotype.Component;

@Component
public class OrderConsumer {
    @JmsListener(destination = "orders.queue")
    public void receive(String message) {
        System.out.println("Received: " + message);
    }
}
```

### Example: Receive a message and send a reply

```java
import org.springframework.jms.annotation.JmsListener;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.stereotype.Component;

@Component
public class OrderReplyConsumer {
    @JmsListener(destination = "orders.queue")
    @SendTo("orders.reply")
    public String process(String order) {
        return "Processed: " + order;
    }
}
```

### Example: Multiple listener methods

```java
import org.springframework.jms.annotation.JmsListener;
import org.springframework.jms.annotation.JmsListeners;
import org.springframework.stereotype.Component;

@Component
public class MultiQueueConsumer {
    @JmsListeners({
        @JmsListener(destination = "orders.queue"),
        @JmsListener(destination = "priority.orders.queue")
    })
    public void receive(String message) {
        System.out.println(message);
    }
}
```

## 3. Jakarta Enterprise Beans (EJB) annotations used for JMS

These are **EJB annotations**, not core JMS annotations. They are used to build a Message-Driven Bean (MDB), a container-managed message consumer.

| Annotation | Meaning | Short example |
|---|---|---|
| `@MessageDriven` | Declares a class as a Message-Driven Bean that receives messages asynchronously. | `@MessageDriven` |
| `@ActivationConfigProperty` | Sets an MDB activation property, such as destination lookup or destination type. | `@ActivationConfigProperty(propertyName="destinationType", propertyValue="jakarta.jms.Queue")` |
| `@TransactionAttribute` | Sets the transaction attribute for an EJB method, including MDB listener processing. | `@TransactionAttribute(TransactionAttributeType.REQUIRED)` |
| `@TransactionManagement` | Selects container-managed or bean-managed transaction management for an EJB. | `@TransactionManagement(TransactionManagementType.CONTAINER)` |

### Example: Message-Driven Bean

```java
import jakarta.ejb.ActivationConfigProperty;
import jakarta.ejb.MessageDriven;
import jakarta.jms.Message;
import jakarta.jms.MessageListener;

@MessageDriven(activationConfig = {
    @ActivationConfigProperty(
        propertyName = "destinationLookup",
        propertyValue = "jms/Orders"
    ),
    @ActivationConfigProperty(
        propertyName = "destinationType",
        propertyValue = "jakarta.jms.Queue"
    )
})
public class OrderMessageBean implements MessageListener {
    @Override
    public void onMessage(Message message) {
        System.out.println("Order message received");
    }
}
```

## 4. Related Spring Messaging annotations

These are not JMS-specific. They are often used as parameters in Spring `@JmsListener` methods to access the message body and headers.

| Annotation | Meaning | Short example |
|---|---|---|
| `@Payload` | Binds the message body to a method parameter. | `receive(@Payload Order order)` |
| `@Header` | Binds one named message header to a parameter. | `receive(@Header("JMSCorrelationID") String id)` |
| `@Headers` | Binds all message headers to a map. | `receive(@Headers Map<String, Object> headers)` |
| `@Valid` | Requests validation of a converted payload when a validation provider is configured. | `receive(@Valid @Payload Order order)` |

### Example: Read payload and a JMS header

```java
import org.springframework.jms.annotation.JmsListener;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.messaging.handler.annotation.Payload;
import org.springframework.stereotype.Component;

@Component
public class PaymentConsumer {
    @JmsListener(destination = "payments.queue")
    public void receive(
            @Payload String payment,
            @Header("JMSCorrelationID") String correlationId) {
        System.out.println(payment);
        System.out.println(correlationId);
    }
}
```

## 5. What to learn first

For a Spring Boot JMS application, focus on these first:

1. `@EnableJms` – enable listener support.
2. `@JmsListener` – consume messages.
3. `@SendTo` – return a reply to a destination.
4. `@Header` and `@Payload` – read message metadata and body.
5. `@JmsHandler` – route messages to typed handler methods.

For Jakarta EE application servers, also learn the Jakarta Messaging resource annotations and EJB `@MessageDriven` / `@ActivationConfigProperty`.

## 6. Important distinction

- **JMS API annotations** configure/inject JMS resources.
- **Spring JMS annotations** configure Spring message listeners and replies.
- **EJB annotations** configure container-managed Message-Driven Beans.
- **Spring Messaging annotations** bind payloads and headers to listener method parameters.

Not every JMS application needs annotations. A standalone Java application using a JMS client library may configure its connection factory and destinations in code or external configuration instead.

## References

- [Jakarta Messaging API](https://jakarta.ee/specifications/messaging/3.1/apidocs/)
- [Spring Framework – Annotation-driven listener endpoints](https://docs.spring.io/spring-framework/reference/integration/jms/annotated.html)
- [Jakarta Enterprise Beans specification](https://jakarta.ee/specifications/enterprise-beans/)
