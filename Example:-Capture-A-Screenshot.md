To test the script below in a docker environment, save it to a file named `main.go` in an otherwise empty directory and run this command from the same location:
```sh
$ docker run -it --rm -v $(pwd):/go/src/test -v $(pwd):/tmp/test mkenney/chromium-headless:latest sh -cexu "cd /go/src/test && (dep init || dep ensure) && go build -o /go/bin/app && /go/bin/app"
```

The screenshot will be written to a file named `example.jpg` in the same location.

```go
package main

import (
	"encoding/base64"
	"io/ioutil"
	"time"

	chrome "github.com/mkenney/go-chrome"
	"github.com/mkenney/go-chrome/protocol/emulation"
	"github.com/mkenney/go-chrome/protocol/page"
	"github.com/mkenney/go-chrome/socket"
)

func main() {
	var err error

	// Define a chrome instance with remote debugging enabled.
	browser := chrome.New(
		&chrome.Args{
			"addr":               []interface{}{"localhost"},
			"disable-extensions": nil,
			"disable-gpu":        nil,
			"headless":           nil,
			"hide-scrollbars":    nil,
			"no-first-run":       nil,
			"no-sandbox":         nil,
			"port":               []interface{}{9222},
			"remote-debugging-address": []interface{}{"0.0.0.0"},
			"remote-debugging-port":    []interface{}{9222},
		},
		"/usr/bin/google-chrome",
		"",
		"",
	)

	// Start the chrome process.
	if err := browser.Launch(); nil != err {
		panic(err.Error())
	}

	// Open a tab and navigate to the URL you want to screenshot
	tab, err := browser.NewTab("https://www.google.com")
	if nil != err {
		panic(err.Error())
	}

	// Enable Page events for this tab
	if err := tab.Socket().Page().Enable(); nil != err {
		panic(err.Error())
	}

	// Enable Page events for this tab
	if err := tab.Socket().Page().Enable(); nil != err {
		panic(err.Error())
	}

	// Create an event handler
	results := make(chan *page.CaptureScreenshotResult)
	loadEventHandler := socket.NewEventHandler(
		"Page.loadEventFired",
		func(response *socket.Response) {

			// Set the device emulation parameters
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
				Format:  "jpeg",
				Quality: 50,
			})
			if nil != err {
				panic(err.Error())
			}

			results <- result
		},
	)

	// Add the handler to the stack for this tab. Multiple handlers can listen
	// to the same event.
	tab.Socket().AddEventHandler(loadEventHandler)

	// Wait for the handler to fire
	for {
		select {
		case result := <-results:

			// Decode the base64 encoded image
			data, err := base64.StdEncoding.DecodeString(result.Data)
			if nil != err {
				panic(err.Error())
			}

			// Write the generated image to a file
			err = ioutil.WriteFile("/tmp/test/example.jpg", data, 0644)
			if nil != err {
				panic(err.Error())
			}
			return
		default:
			time.Sleep(time.Millisecond * 100)
		}
	}
}
```
