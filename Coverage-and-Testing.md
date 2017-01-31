[Tape](//medium.com/javascript-scene/6aa105d8eaf4) is used for [testing](../tree/master/test) in this project.

# Coverage: the original way

Test cases are loaded through [babel require hook](/babel/babel/tree/master/packages/babel-register), and the require hook is registered with compiled version of the convert function(`/lib/convert.js`), which is [instrumented](//stackoverflow.com/a/15255940/4578017) by [istanbul](/gotwarlost/istanbul) when loading.

The coverage map of compiled version is generated after running test cases, and transformed to coverage of original source(`/src/*`) by [remap](/SitePen/remap-istanbul). This tool use source maps to [find](/mozilla/source-map#sourcemapconsumerprototypeoriginalpositionforgeneratedposition) source locations of coverage hits, coverage locations are dropped if source locations can't be found.

# Coverage: the modern way

Since the convert function becomes self-hosting(testing is self-hosted from [the beginning](/commit/d65d3ea850c7f95e4560b7ae31603cca772aaac3)), the instrumentation step can be done while code transformation, instead of instrumenting compiled code via `istanbul` require hook.

Coverage tool is switched to [nyc](/istanbuljs/nyc) for that. 

The testing still starts with registering babel require hook with compiled version of parse (and convert) function, with additional [instrument plugin](/istanbuljs/babel-plugin-istanbul). The hook is used to (and only for) directly load the source(/src/*.ls) and apply instrumentation, and instrumented source is used to register babel require hook [again](../blob/master/test/run.ls#L13), to load test cases.

Coverage is more accurate in this way, since the [instrumentation is done with source location](/istanbuljs/istanbul-lib-instrument/blob/master/src/visitor.js#L200), no need to transform it back with source maps, information loss is avoided.

