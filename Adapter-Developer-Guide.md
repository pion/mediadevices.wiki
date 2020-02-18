**This page is meant for developers who are interested in creating/maintaining new/current adapters. If you're only interested in using them, you probably want to visit the [driver usage page](Driver-Usage) instead.**

In overview, all adapters have to implement the following interface:

```go
type Adapter interface {
	Open() error
	Close() error
	Properties() []prop.Media
}
```

### Open

This method opens the underlying hardware through an OS interface. At this point, the adapter user can start getting its `Properties` and get data from it through, `VideoRecord` or `AudioRecord`.

### Close

Close is a clean up method to free all used resources and stop the underlying hardware from transmitting data.

### Properties

Properties return a list of `prop.Media` that the adapter supports. These values will later be chosen by the adapter user for `VideoRecord` or `AudioRecord`.