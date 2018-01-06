```go
package main

import (
	chrome "github.com/mkenney/go-chrome"
	"github.com/mkenney/go-chrome/cdtp/emulation"
	"github.com/mkenney/go-chrome/cdtp/page"
)

func main() {
	var err error

	// ... snip ... //

	// Set the device emulation parameters
	metricsOverride := <-tab.Emulation().SetDeviceMetricsOverride(
		&emulation.SetDeviceMetricsOverrideParams{
			Width:  1440,
			Height: 1440,
			ScreenOrientation: &emulation.ScreenOrientation{
				Type:  "portraitPrimary",
				Angle: 90,
			},
		},
	)
	if nil != metricsOverride.CDTPError {
		panic(metricsOverride.CDTPError.Error())
	}

	// Capture the current screenshot
	screenshot := <-tab.Page().CaptureScreenshot(
		&page.CaptureScreenshotParams{
			Format:  "jpeg",
			Quality: 50,
		},
	)
	if nil != screenshot.CDTPError {
		panic(screenshot.CDTPError.Error())
	}
}
```