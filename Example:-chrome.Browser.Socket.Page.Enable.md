Enable page events for a tab

```go
package main

import (
	chrome "github.com/mkenney/go-chrome"
)

func main() {
	var err error

	// ... snip ... //

	// Enable Page events for this tab
	if enableResult := <-tab.Page().Enable(); nil != enableResult.CDTPError {
		panic(enableResult.CDTPError.Error())
	}
}
```
