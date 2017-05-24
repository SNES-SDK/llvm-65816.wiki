Unfortunately, the C standard requires floating-point arithmetic. WDC816CC supports it as well, so we pretty much have to have it eventually.

When the time comes, we should probably just use [SoftFloat](http://www.jhauser.us/arithmetic/SoftFloat.html) and call it a day. It's written in C, so it will be slower than it could be, but anyone looking for performance should stay the hell away from floating point.
