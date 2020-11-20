Arc has a very basic API that is still WIP. But still, alot of data and things can still be accessed.

# Events

### PlayerViolationEvent

`PlayerViolationEvent` is invoked when a player violates a check. Here you can receive the check failed, the violation level and information.

```java
    @EventHandler
    private void onViolation(PlayerViolationEvent event) {
        final var player = event.getPlayer();
        final var check = event.checkFailed();

        log.print("Player: " + player.getName() + " failed " + check.getName() + " in category " + check.category() + " with level " + event.violationLevel());
        log.debug("Information: " + event.information());

        if (player.didSomething()) {
            event.setCancelled(true);
        }

    }
```

### PostPlayerViolationEvent

`PostPlayerViolationEvent` is invoked after the violation has been processed. 

Here you can retrieve certain actions like if the result was to ban, kick, notify, etc.

```java
    @EventHandler
    private void onPostViolation(PostPlayerViolationEvent event) {
        final var player = event.getPlayer();
        final var check = event.checkFailed();
        
        if(event.result().cancel()) {
            log.debug("Cancel");
        }
        
        if(event.result().kick()) {
            log.debug("kicked")
        }
        
        if(event.result().ban()) {
            log.debug("banning")
        }
    }
```

# Accessing data

### MovingData
```MovingData.get(player)```

### PacketData
```PacketData.get(player)```

Other types will also follow the same format.



