```go
import (
	chrome "github.com/mkenney/go-chrome"
    "github.com/mkenney/go-chrome/socket"
    "github.com/mkenney/go-chrome/protocol/page"
)

func main() {
    var err error

    // ... snip ... //

    // Create a function to execute when the page load event fires
    captureScreenshot = func() {
        // ... snip ... //
    }

    // Create an event handler
    results := make(chan interface{})
	loadEventHandler := sock.NewEventHandler("Page.loadEventFired", func(response *sock.Response) {
        // Code here will execute when the event fires
        results <- renderScreenshot()
	})

    // Add the handler to the stack for this tab. Multiple handlers can listen
    // to the same event.
    tab.Socket().AddEventHandler(loadEventHandler)
}
```










    screenshotChan := make(chan *page.CaptureScreenshotResult)
    captureScreenshot = func() {

        // Set the viewport parameters
        err = tab.Socket().Emulation().SetDeviceMetricsOverride(&emulation.SetDeviceMetricsOverrideParams{
            Width:  1440,
            Height: 1440,
            ScreenOrientation: &emulation.ScreenOrientation{
                Type:  "portraitPrimary",
                Angle: 90,
            },
        })
        if nil != err {
            panic(err.Error())
        }

        // Capture the current screenshot
        result, err := tab.Socket().Page().CaptureScreenshot(&page.CaptureScreenshotParams{
            Format: "jpeg",
            Quality: 50,
        })
        if nil != err {
            panic(err.Error())
        }

        chan <- result
    }