---
title: Set up a composite bean
last_modified_at: 2026-12-05
tags:
  - java
  - spring
  - composition
toc: true
toc_label: 'My Table of Contents'
toc_icon: 'cog'
classes: wide
---

When an interface has several implementations, compose them into one bean that implements the same interface. Callers then depend on that one bean.

**TL;DR**

- **Composition** builds one bean from other beans of the same interface. The result is a **composite bean**.
- Callers use a composite bean like any single implementation.
- A composite can **route** a call to one implementation, **broadcast** it to all of them, or **fall back** through them in order.
- A composite can contain other composites.
- Composition fits a choice that changes per call. A choice fixed at startup needs only Spring configuration.

## 1. The problem

An interface lets a caller use an implementation without knowing which one it is. That works while there is one implementation.

When several implementations are in use at the same time, every call needs a decision: which of them take the call, in what order, what happens when one fails, and how several results become one. Making that decision takes knowledge of the implementations. If the caller makes it, the caller has to know every implementation, and the interface no longer hides them.

The same problem appears in many places:

- a payment that goes to the provider the customer picked
- an event that several handlers must all receive
- a lookup that tries the cache first and the database second

This post uses notifications as the example. There is one interface and three implementations.

```java
public enum Channel { EMAIL, SMS, PUSH }

public record Notification(String userId, Channel preferredChannel, String text) {}

public interface Notifier {

    /** Sends the notification. Throws NotificationException when it cannot be sent. */
    void send(Notification notification);
}

public class NotificationException extends RuntimeException {

    public NotificationException(String message) {
        super(message);
    }
}

@Component
public class EmailNotifier implements Notifier { /* ... */ }

@Component
public class SmsNotifier implements Notifier { /* ... */ }

@Component
public class PushNotifier implements Notifier { /* ... */ }
```

A service that sends a notification has to pick an implementation. With nothing else in place, the service does the picking itself.

```java
@Service
public class OrderService {

    private final EmailNotifier email;
    private final SmsNotifier sms;
    private final PushNotifier push;

    // constructor omitted

    public void confirm(Order order) {
        var notification = new Notification(order.userId(), order.preferredChannel(), "Your order is confirmed.");
        switch (notification.preferredChannel()) {
            case EMAIL -> email.send(notification);
            case SMS -> sms.send(notification);
            case PUSH -> push.send(notification);
        }
    }
}
```

`OrderService` now depends on all three implementations, so a fourth channel means editing it. Any other service that sends notifications needs the same `switch`.

## 2. Composition

Composition is a relationship between a whole and its parts. An object is built from other objects and uses them to do its work.

This post uses one form of it, where the whole has the same interface as its parts. A `Notifier` is built from other `Notifier` objects. That whole is a **composite bean**.

A caller cannot tell a composite bean from a single implementation, so `OrderService` needs only the interface.

```java
@Service
public class OrderService {

    private final Notifier notifier;

    public OrderService(Notifier notifier) {
        this.notifier = notifier;
    }

    public void confirm(Order order) {
        notifier.send(new Notification(order.userId(), order.preferredChannel(), "Your order is confirmed."));
    }
}
```

The decision about each call now lives inside the composite. Three ways of deciding come up often.

| Way | The call goes to | Here | In Spring |
|---|---|---|---|
| Route | One part, picked by a key or a rule | `RoutingNotifier` | `AbstractRoutingDataSource`, `HandlerMethodArgumentResolverComposite` |
| Broadcast | Every part | `BroadcastNotifier` | `CompositeItemWriter` |
| Fallback | Each part in order, until one succeeds | `FallbackNotifier` | `CompositeCacheManager` |

Three of these Spring classes have `Composite` in their name, and each forwards differently. The textbook Composite pattern forwards to every part, which is the broadcast row. Route and fallback keep the same structure and change how the call is forwarded.

### 2.1 Route to one

The notification carries a key, and a map from key to implementation picks the one that handles it.

```java
public class RoutingNotifier implements Notifier {

    private final Map<Channel, Notifier> notifiers;

    public RoutingNotifier(Map<Channel, Notifier> notifiers) {
        if (!notifiers.keySet().containsAll(EnumSet.allOf(Channel.class))) {
            throw new IllegalArgumentException("Every channel needs a notifier. Mapped: " + notifiers.keySet());
        }
        this.notifiers = Map.copyOf(notifiers);
    }

    @Override
    public void send(Notification notification) {
        notifiers.get(notification.preferredChannel()).send(notification);
    }
}
```

The constructor check is there for the missing key. `Channel` is an enum, so every key is known in advance, and a missing entry can stop the application at startup. Without the check, the first notification for an unmapped channel fails with a `NullPointerException` that does not name the channel.

When keys come from outside, for example a string in a request, there is no complete list to check. Unknown keys then need a default implementation, or an exception that names the key.

When several composites route by key, the lookup can move into a small interface of its own, such as `Resolver<K, V>` with one method that returns the implementation for a key. The routing composite then holds a resolver in place of the map, and the rule for a missing key is written once.

### 2.2 Broadcast to all

Every implementation gets every call. This is how the textbook Composite pattern forwards.

```java
public class BroadcastNotifier implements Notifier {

    private static final Logger log = LoggerFactory.getLogger(BroadcastNotifier.class);

    private final List<Notifier> notifiers;

    public BroadcastNotifier(List<Notifier> notifiers) {
        this.notifiers = List.copyOf(notifiers);
    }

    @Override
    public void send(Notification notification) {
        int sent = 0;
        for (Notifier notifier : notifiers) {
            try {
                notifier.send(notification);
                sent++;
            } catch (NotificationException e) {
                log.warn("Notifier failed: {}", notifier.getClass().getSimpleName(), e);
            }
        }
        if (sent == 0) {
            throw new NotificationException("No notifier sent the notification");
        }
    }
}
```

Two choices are built into this class. A notifier that fails is logged, and the others still run. The broadcast itself fails only when every notifier failed.

Both are business decisions. Another application may need every channel to succeed, or may need to stop at the first failure.

### 2.3 Fall back in order

The implementations are tried in order, and the first success ends the call. The Chain of Responsibility pattern describes the same idea.

```java
public class FallbackNotifier implements Notifier {

    private static final Logger log = LoggerFactory.getLogger(FallbackNotifier.class);

    private final List<Notifier> notifiers;

    public FallbackNotifier(List<Notifier> notifiers) {
        this.notifiers = List.copyOf(notifiers);
    }

    @Override
    public void send(Notification notification) {
        for (Notifier notifier : notifiers) {
            try {
                notifier.send(notification);
                return;
            } catch (NotificationException e) {
                log.warn("Notifier failed, trying the next: {}", notifier.getClass().getSimpleName(), e);
            }
        }
        throw new NotificationException("Every notifier failed");
    }
}
```

The order of the list is the rule here, so it should be written in one place.

A fallback also needs a way for an implementation to say that it did not handle the call. For `Notifier` that is a `NotificationException`. The class catches only that exception, so a bug in a notifier, such as a `NullPointerException`, still stops the call. An interface that returns a value could use an empty `Optional` instead.

## 3. Wiring in Spring

The composition is written once, in a configuration class.

```java
@Configuration
public class NotifierConfig {

    @Bean
    @Primary
    public Notifier notifier(EmailNotifier email, SmsNotifier sms, PushNotifier push) {
        return new RoutingNotifier(Map.of(
            Channel.EMAIL, email,
            Channel.SMS, sms,
            Channel.PUSH, new FallbackNotifier(List.of(push, sms))
        ));
    }
}
```

`PUSH` maps to a `FallbackNotifier` that tries push and then SMS. A composite inside a composite works because both are `Notifier` objects. The result is a small tree. A `BroadcastNotifier` is built the same way, from a list of notifiers, for a notification that must reach every channel.

`@Primary` is needed because four beans now have the type `Notifier`. It tells Spring which one to inject when a class asks for a single `Notifier`. Without it, Spring fails at startup with `NoUniqueBeanDefinitionException`, unless the parameter name happens to match the bean name.

The method takes the concrete classes as parameters. Spring could inject a `List<Notifier>` instead, but then the order depends on bean registration unless every class has `@Order`. Listing the beans by name keeps the whole composition readable in one method. List injection fits declared keys, as section 3.1 shows, because a map built from the keys does not depend on the order.

None of the composites has a Spring annotation. A unit test can build one with `new` and a few fake notifiers.

### 3.1 Where the key is declared

In the wiring above, the configuration class knows which key belongs to which implementation. The other option is to let each implementation declare its own key.

That declaration should not go on `Notifier`. A composite is a `Notifier` too, and a `FallbackNotifier` has no single key. A narrower interface for the routable implementations leaves `Notifier` unchanged.

```java
public interface ChannelNotifier extends Notifier {

    Channel channel();
}

@Component
public class EmailNotifier implements ChannelNotifier {

    @Override
    public Channel channel() {
        return Channel.EMAIL;
    }

    // send() as before
}
```

The configuration then builds the map from whatever implementations exist.

```java
@Bean
@Primary
public Notifier notifier(List<ChannelNotifier> notifiers) {
    return new RoutingNotifier(notifiers.stream()
        .collect(Collectors.toMap(ChannelNotifier::channel, Function.identity())));
}
```

`Collectors.toMap` rejects a duplicate key, so two implementations that claim the same channel stop the application at startup. The constructor check in `RoutingNotifier` still catches a channel that nobody claims.

| | Key written in the configuration | Key declared by each implementation |
|---|---|---|
| Adding an implementation | Add the class and one map entry | Add the class only |
| Reading the whole routing | One method | One class per implementation |
| One implementation under two keys | Possible | Not possible |

Writing the keys in the configuration suits a small, known set of implementations. Declared keys suit a set that other teams or plugins extend, because nobody has to edit the configuration class.

A yes/no method such as `supports(input)` is for a different case, where the match is a rule that only the implementation knows and cannot be written as one key. Spring Security's `AuthenticationProvider` is designed that way. The composite then has to ask each implementation in turn, and when two of them accept the same input, the first one wins without an error.

## 4. When not to use it

A composite bean is for a choice that changes from call to call.

If the application uses one implementation for its whole lifetime, such as a fake notifier in tests and a real one in production, the choice belongs to the deployment. `@Primary`, `@Profile`, and `@ConditionalOnProperty` already cover that. A composite bean would only add a class.

## 5. Trade-offs

The call site no longer shows which implementation ran. When a notification goes missing, the logs have to answer that, which is why the broadcast and fallback classes log every failure they catch.

Broadcast and fallback call the notifiers one after another. The caller waits for every notifier that runs, including any that time out.

Retries can repeat a delivery. If the caller retries after one channel has already sent the notification, that channel sends it again. [Preventing Duplicate Actions During Retries]({% post_url 2021-09-01-preventing-duplicate-actions-during-retries %}) covers how to make a retry safe.

## 6. The idea as a skill

A coding agent meets the same problem whenever a task adds or uses another implementation, and the request rarely says where the decision should live. A skill is a file of instructions that an agent loads when a task matches its description. The skill below gives the agent the idea from this post without Spring or Java, so it applies in any language.

To use it, save it as `SKILL.md` in a folder named `compose-implementations` in your agent's skills folder.

```markdown
---
name: compose-implementations
description: Decide where the choice between several implementations of one interface belongs, in any language. Use when a task adds another implementation (a provider, handler, strategy, or similar) to an interface, protocol, trait, abstract class, or function type that already has others; when a request asks to use one implementation in some cases and another in other cases, to use several together, or to use one when another fails; or when a caller picks an implementation with if/switch/match, loops over a list of implementations, or catches an error to try another one. Use it even when the user asks only for the feature and never mentions design.
---

# Compose implementations

## The idea

An abstraction (an interface, protocol, trait, or function type) lets a caller use an
implementation without knowing which one it is. That holds while there is one implementation.

When several implementations are in use at the same time, every call needs a decision:
which of them take the call, in what order, what happens when one fails, and how several
results become one. Making that decision takes knowledge of the implementations. If it sits
in a caller, the caller depends on every implementation, the abstraction no longer hides
them, and the next caller copies the decision.

Give the decision one home: a **composite**. A composite is an implementation of the
abstraction that is built from other implementations of the same abstraction. Callers keep
depending on the abstraction only. A composite is itself an implementation, so composites
can contain composites.

A feature request rarely mentions this decision. Notice it, put it in one place, and tell
the user how you answered it.

## When not to use it

- The choice is fixed when the program starts and does not change from call to call. Use
  configuration or dependency injection.
- There is one implementation, or a wrapper around one.
- The parts are stages, and each receives the output of the previous one. A pipeline is a
  different relationship.

## Steps

1. Name the abstraction, its implementations, and every place that decides between them now.

2. Look for an existing home. If the codebase, framework, or standard library already has a
   composite, router, registry, or dispatcher for this abstraction, extend it. A second
   mechanism would split the decision again.

3. Answer four questions. Take the answers from the request and the existing code. When an
   answer is a business rule that neither states, ask the user, or choose the least
   surprising answer and say that you assumed it.
   - Which parts take the call, and what if none does (unknown key, empty list)?
   - In what order?
   - When a part fails: stop, continue with the others, or try the next?
   - How do several results become one, and when does the composite itself fail?

   Three combinations are common. Others exist, such as round robin or first to respond,
   and the same four questions cover them.

   | Name      | Which parts                  | When a part fails     | Result                            |
   |-----------|------------------------------|-----------------------|-----------------------------------|
   | Route     | One, picked by a key         | The failure passes on | That part's result                |
   | Broadcast | All                          | Choose                | Choose: any, all, or merged       |
   | Fallback  | In order, until one succeeds | Try the next          | First success; fail when all fail |

4. Check the contract before you compose. A composite needs each part to signal failure in
   one clear way. If the abstraction has no such signal, do not change its contract quietly
   to suit the composite. Tell the user what is missing and propose the change.

5. Build the composite in the language's own form for "same contract": a type that
   implements the abstraction and holds the parts, or a function that takes functions of
   one type and returns a function of that type. Keep the parts unaware of each other.
   - Route with a closed set of keys: verify at construction that every key has a part, so a
     gap fails at startup. With an open set, use a default part or an error that names the
     key.
   - A route can keep the key-to-part mapping in one place, or let each part declare its own
     key. Prefer the mapping when the set is small and known. Prefer declared keys when
     other people add parts.
   - Put a declared key on a narrower abstraction for the routable parts, not on the shared
     one. A composite is also an implementation and has no single key. Declare the key as a
     value, so that duplicates fail at startup. Use a yes/no method only when the match is a
     rule that cannot be written as one key.

6. Assemble it in one place, where the program builds and connects its objects. Give callers
   the abstraction, never the concrete parts.

7. Log which part failed or was skipped. The call site no longer shows which part ran.

## Size of the change

- A new decision goes into a composite from the start.
- If the decision lives in exactly one caller and your change keeps it there, you may leave
  it. Say so.
- If your change would create a second copy of the decision, compose.
- If the decision is already scattered over many callers, make the requested change without
  adding another copy. Then tell the user what a consolidation would involve. Do not
  refactor the callers unasked.

## Report

End with a short note: where the decision lives now, your answer to each of the four
questions, and which answers you assumed.
```
