Arc has a very basic API that is still WIP. But still, alot of data and things can still be accessed.

# Events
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