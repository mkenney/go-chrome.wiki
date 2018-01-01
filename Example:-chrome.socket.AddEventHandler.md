```go
package main

import (
    chrome "github.com/mkenney/go-chrome"
    "github.com/mkenney/go-chrome/socket"
)

func main() {
    var err error

    // ... snip ... //

    // Create an event handler for the Page.loadEventFired event
    loadEventHandler := socket.NewEventHandler(
        "Page.loadEventFired",
        func(response *socket.Response) {
            // ... Code here will execute when the event fires ... //
        },
    )

    // Add the handler to the stack for this tab. Multiple handlers can listen
    // to the same event.
    tab.AddEventHandler(loadEventHandler)
}
```
