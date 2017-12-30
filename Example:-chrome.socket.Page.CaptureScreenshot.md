```go
package main

import (
    chrome "github.com/mkenney/go-chrome"
	"github.com/mkenney/go-chrome/protocol/emulation"
    "github.com/mkenney/go-chrome/protocol/page"
)

func main() {
    var err error

    // ... snip ... //

    // Set the device emulation parameters
    err = tab.Socket().Emulation().SetDeviceMetricsOverride(
        &emulation.SetDeviceMetricsOverrideParams{
            Width:  1440,
            Height: 1440,
            ScreenOrientation: &emulation.ScreenOrientation{
                Type:  "portraitPrimary",
                Angle: 90,
            },
        },
    )
    if nil != err {
        panic(err.Error())
    }

    // Capture the current screenshot
    result, err := tab.Socket().Page().CaptureScreenshot(
        &page.CaptureScreenshotParams{
            Format:  "jpeg",
            Quality: 50,
        },
    )
    if nil != err {
        panic(err.Error())
    }
}
```