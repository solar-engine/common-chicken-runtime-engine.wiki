# WARNING: THIS DOCUMENTATION IS FOR CCRE v2, NOT CCRE v3!

See the readme on the [main page](https://github.com/flamingchickens1540/Common-Chicken-Runtime-Engine/) for the correct documentation.

# The Concurrency Framework

[Back to the previous tutorial]([Tutorial 2.6] Constant Tuning)

The CCRE provides a few useful classes for writing concurrent/multithreaded code, which may prove to be helpful. (They are also used internally within the CCRE for similar purposes.)

## ReporterThread

All CCRE multithreading uses the `ReporterThread` class as a base. Using this is similar to using a normal `Thread`, but it has some additional features.

Example of use:

    ReporterThread visionTracker = new ReporterThread("Vision-Tracker") {
        protected void threadBody() throws Throwable {
            // Perform main vision-tracking loop.
        }
    };
    visionTracker.start();

Some of the features demonstrated (or not demonstrated) here:

* ReporterThreads require a thread name to be specified. They will automatically append a unique ID to the name, so the above code might start a thread named "Vision-Tracker-7", and later "Vision-Tracker-10", where each number at the end would be a globally unique ReporterThread number. This means that you can have nice thread names without much thought.
* `threadBody()` is declared abstract, so any implementation of ReporterThread MUST define `threadBody()`. This makes it easier to use it with NetBeans, since you can write `new ReporterThread("name");` and then hit Alt+Enter, Enter and it will autocomplete the entire section for you.
* `threadBody()` can throw ANY exceptions! ReporterThread will gracefully handle anything thrown, and it will be logged using the CCRE Logging Framework.
* If anyone calls the run() method manually, they will get an exception instead of the thread's main code running again in the wrong thread.

## CollapsingWorkerThread

Sometimes, you need to cause a snippet of code to run in a new thread whenever an event happens. This is what CollapsingWorkerThread does!

Example of use:

    CollapsingWorkerThread i2cNotify = new CollapsingWorkerThread("I2C-Notifier") {
        protected void doWork() throws Throwable {
            // Resend data.
        }
    };
    i2cNotify.triggerWhen(Igneous.joystick1.getButtonSource(10));
    Cluck.publish("i2c-notify-running", i2cNotify.getRunningStatus());

Some features demonstrated (or not demonstrated) here:

* CollapsingWorkerThread will be readied for execution when it is triggered - it's an EventOutput. It does have a `triggerWhen()` method to make this easier, and you can also call `trigger()` directly.
* If the CollapsingWorkerThread is triggered multiple times in a row before finishing the `doWork()` method, the extra times will be ignored and it will still only run once. (Including if it is triggered again while `doWork()` is running.)
* CollapsingWorkerThread has a `getRunningStatus()` method that returns a BooleanInput representing whether the thread is actively running the `doWork()` method.
* Any exceptions may be thrown from `doWork()`. The CollapsingWorkerThread will intercept these and log them, but still work if triggered again.

## ConcurrentDispatchArray

Have you ever gotten an annoying ConcurrentModificationException while writing concurrent code? This occurs when two different threads (or two different parts of the same thread) try to modify a collection simultaneously. This can be solved by synchronizing around all uses of the collection, but this means that only one reader or writer can be working with it.

A ConcurrentDispatchArray is a collection that copies the internal array every time that it's modified. This means that it is *not* appropriate for collections that change often, but is useful for rarely-written, often-read collections. It is, specifically, used in the implementations of Status channels because this means that adding or removing a listener won't cause any current calls to `set()` or `event()` to throw exceptions. It works fine here because rarely are listeners added or removed, and often are the Status channels modifier or produced.

`ConcurrentDispatchArray` implements `CCollection`, so you can use it as a standard CCRE collection:

    ConcurrentDispatchArray arr = new ConcurrentDispatchArray();
    eventOccurred.send(new EventOutput() {
        public void event() {
            arr.add(System.currentTimeMillis());
        }
    });
    Cluck.publish("report-events", new EventOutput() {
        public void event() {
            Iterator it = arr.iterator()
            while (it.hasNext()) {
                Logger.info("Occurred at: " + it.next());
                it.remove();
            }
        }
    });

Notice how this code will not fail, regardless of how the event occurrences and the reporting are interleaved. It won't report events from while the reporting occurred, but they won't be removed either, so they'll be reported the subsequent time that reporting occurs.

Note that:

* If an element is removed during an iteration, it will still be reported be the iterator.
* If the iterator's `.remove()` method is invoked on an element otherwise removed, no error will occur.
* All methods will occur with values available at one specific point in time. If the list is otherwise modified, an arbitrary point in time during that modification will be when the method will seem to have been called.
* ConcurrentDispatchArray, in addition to CCollection methods, also implements `addIfNotFound()`, which only adds an element if it is not currently in the array, and returns if it was. Since this always occurs at a specific point in time, if two threads call `addIfNotFound()` at the same time with the same object, it will be guaranteed to be added exactly once, and exactly one of the two calls will return true, while the other will return false.

Next: [The Networking Framework]([Tutorial 3.2] The Networking Framework)